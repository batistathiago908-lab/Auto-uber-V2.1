-- UberServer.lua
-- Script (ServerScriptService)
-- Sistema "Uber" seguro (toda a lógica sensível no servidor).
-- Use apenas em seu próprio Place.

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

-- Criar / obter folder e RemoteEvents
local uberFolder = ReplicatedStorage:FindFirstChild("Uber")
if not uberFolder then
    uberFolder = Instance.new("Folder")
    uberFolder.Name = "Uber"
    uberFolder.Parent = ReplicatedStorage
end

local function getOrCreateEvent(name)
    local e = uberFolder:FindFirstChild(name)
    if not e then
        e = Instance.new("RemoteEvent")
        e.Name = name
        e.Parent = uberFolder
    end
    return e
end

local RE_RequestRide    = getOrCreateEvent("RequestRide")    -- client -> server (simulação/pedidos)
local RE_AcceptRide     = getOrCreateEvent("AcceptRide")     -- client -> server (aceitar)
local RE_ServerToClient = getOrCreateEvent("ServerToClient") -- server -> client (mensagens/coords)
local RE_RequestAction  = getOrCreateEvent("RequestAction")  -- client -> server (teleport / completePickup / completeDropoff)

-- Configurações
local PICKUP_STAY_TIME   = 3         -- segundos para ficar dentro do pickup/dest
local TELEPORT_DELAY     = 2.5       -- segundos antes do teleporte
local TELEPORT_COOLDOWN  = 3         -- segundos entre teleports permitidos por player
local CHECK_SIZE         = Vector3.new(6, 4, 6)
local CHECK_TRANSPARENCY = 0.6

-- Whitelist de automações (apenas para desenvolvimento / admins)
-- Substitua 12345678 pelo seu UserId se quiser autorizar automações fora do Studio.
local ALLOWED_AUTOMATION_USERIDS = {
    -- [12345678] = true,
}

-- Pasta para checkpoints temporários
local checkpointsFolder = workspace:FindFirstChild("Uber_TempCheckpoints")
if not checkpointsFolder then
    checkpointsFolder = Instance.new("Folder")
    checkpointsFolder.Name = "Uber_TempCheckpoints"
    checkpointsFolder.Parent = workspace
end

-- Estado das corridas
-- key = player.UserId -> { pickupPart, destPart, stage = "waitingPickup"/"inRide" }
local activeRides = {}

-- Rate-limiting / debounces
local lastTeleportTime = {} -- userId -> os.time()

-- Funções utilitárias
local function makeCheckpoint(position, name, color)
    local p = Instance.new("Part")
    p.Name = name or "Checkpoint"
    p.Size = CHECK_SIZE
    p.Anchored = true
    p.CanCollide = false
    p.Transparency = CHECK_TRANSPARENCY
    p.BrickColor = BrickColor.new(color or "Bright yellow")
    p.CFrame = CFrame.new(position + Vector3.new(0, CHECK_SIZE.Y/2, 0))
    p.Parent = checkpointsFolder

    local gui = Instance.new("BillboardGui")
    gui.Size = UDim2.new(0,140,0,40)
    gui.Adornee = p
    gui.AlwaysOnTop = true
    gui.Parent = p

    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(1,0,1,0)
    label.BackgroundTransparency = 1
    label.TextColor3 = Color3.new(1,1,1)
    label.TextStrokeTransparency = 0
    label.Text = name or "Checkpoint"
    label.Font = Enum.Font.SourceSansBold
    label.TextScaled = true
    label.Parent = gui

    return p
end

local function removeCheckpoint(part)
    if part and part.Parent then
        part:Destroy()
    end
end

local function isPlayerInsidePart(player, part)
    if not (player and player.Character and part) then return false end
    local hrp = player.Character:FindFirstChild("HumanoidRootPart")
    if not hrp then return false end
    local localPos = part.CFrame:PointToObjectSpace(hrp.Position)
    local half = part.Size / 2
    return math.abs(localPos.X) <= half.X and math.abs(localPos.Y) <= half.Y and math.abs(localPos.Z) <= half.Z
end

local function waitStayInside(player, part, stayTime)
    local elapsed = 0
    local interval = 0.1
    while elapsed < stayTime do
        if not (player and player.Character and part) then return false end
        if not isPlayerInsidePart(player, part) then
            return false
        end
        RunService.Heartbeat:Wait()
        elapsed = elapsed + interval
    end
    return true
end

local function canPlayerAutoOperate(player)
    if RunService:IsStudio() then return true end
    if ALLOWED_AUTOMATION_USERIDS[player.UserId] then return true end
    return false
end

-- Limpa corrida do player (quando finaliza ou sai)
local function clearRideForPlayer(userId)
    local ride = activeRides[userId]
    if ride then
        removeCheckpoint(ride.pickupPart)
        removeCheckpoint(ride.destPart)
        activeRides[userId] = nil
    end
end

-- Handler: RequestRide (simulação de pedido vindo de um passageiro)
RE_RequestRide.OnServerEvent:Connect(function(player, passengerPosition, destinationPosition)
    -- Segurança básica de parâmetros
    if typeof(passengerPosition) ~= "Vector3" or typeof(destinationPosition) ~= "Vector3" then
        RE_ServerToClient:FireClient(player, "Error", "Parâmetros inválidos para RequestRide.")
        return
    end

    -- Simulação simples: "atribui" a corrida ao próprio player (em sistema real,
    -- você notificaria motoristas e outra lógica faria a atribuição).
    -- Para fins de teste, disparamos um evento client-side que pede ao cliente confirmar.
    RE_ServerToClient:FireClient(player, "RideAssigned", { passengerPosition = passengerPosition, destinationPosition = destinationPosition })
end)

-- Handler: AcceptRide (o cliente envia para o servidor quando aceita/para iniciar a corrida)
RE_AcceptRide.OnServerEvent:Connect(function(player, passengerPosition, destinationPosition)
    if typeof(passengerPosition) ~= "Vector3" or typeof(destinationPosition) ~= "Vector3" then
        RE_ServerToClient:FireClient(player, "Error", "Parâmetros inválidos ao aceitar.")
        return
    end

    -- Limpar corrida anterior deste jogador (se existir)
    clearRideForPlayer(player.UserId)

    -- Criar checkpoints
    local pickup = makeCheckpoint(passengerPosition, "Pickup_"..player.UserId, "Bright green")
    local dest   = makeCheckpoint(destinationPosition, "Dest_"..player.UserId, "Bright blue")
    dest.Transparency = 1 -- destino oculto até o pickup ser confirmado

    activeRides[player.UserId] = {
        pickupPart = pickup,
        destPart = dest,
        stage = "waitingPickup"
    }

    RE_ServerToClient:FireClient(player, "PickupCreated", pickup.Position)
    print("[UberServer] Corrida criada para", player.Name, "Pickup:", tostring(pickup.Position), "Dest:", tostring(dest.Position))
end)

-- Handler: ações do cliente (teleport, completePickup, completeDropoff)
RE_RequestAction.OnServerEvent:Connect(function(player, action, checkpointType)
    local ride = activeRides[player.UserId]
    if not ride then
        RE_ServerToClient:FireClient(player, "Error", "Sem corrida ativa.")
        return
    end

    if action == "teleport" then
        local now = os.time()
        if lastTeleportTime[player.UserId] and (now - lastTeleportTime[player.UserId] < TELEPORT_COOLDOWN) then
            RE_ServerToClient:FireClient(player, "Error", "Aguarde antes de pedir outro teleporte.")
            return
        end

        -- só permite teleporte automático em Studio ou para userIds na whitelist
        if not canPlayerAutoOperate(player) then
            RE_ServerToClient:FireClient(player, "Error", "Teleporte automático não permitido neste servidor.")
            return
        end

        local targetPart = (checkpointType == "pickup") and ride.pickupPart or ride.destPart
        if not targetPart then
            RE_ServerToClient:FireClient(player, "Error", "Checkpoint não encontrado.")
            return
        end

        RE_ServerToClient:FireClient(player, "Info", "Teleportando em "..TELEPORT_DELAY.."s...")
        wait(TELEPORT_DELAY)

        if player and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
            -- Teleporte executado no servidor (evita manipulação client-side)
            local hrp = player.Character.HumanoidRootPart
            hrp.CFrame = targetPart.CFrame + Vector3.new(0, 3, 0)
            lastTeleportTime[player.UserId] = os.time()
            RE_ServerToClient:FireClient(player, "Teleported", targetPart.Position)
            print("[UberServer] Teleport realizado para", player.Name, "->", targetPart.Name)
        else
            RE_ServerToClient:FireClient(player, "Error", "Não foi possível teleportar (personagem ausente).")
        end

    elseif action == "completePickup" then
        if ride.stage ~= "waitingPickup" then
            RE_ServerToClient:FireClient(player, "Error", "Pickup não disponível.")
            return
        end

        RE_ServerToClient:FireClient(player, "Info", "Aguardando "..PICKUP_STAY_TIME.."s dentro do pickup...")
        local ok = waitStayInside(player, ride.pickupPart, PICKUP_STAY_TIME)
        if not ok then
            RE_ServerToClient:FireClient(player, "Error", "Saiu da área antes do tempo.")
            return
        end

        ride.stage = "inRide"
        ride.destPart.Transparency = CHECK_TRANSPARENCY -- revela destino
        RE_ServerToClient:FireClient(player, "PickupDone", ride.destPart.Position)
        print("[UberServer] Pickup confirmado por", player.Name)

    elseif action == "completeDropoff" then
        if ride.stage ~= "inRide" then
            RE_ServerToClient:FireClient(player, "Error", "Ainda não em rota.")
            return
        end

        RE_ServerToClient:FireClient(player, "Info", "Aguardando "..PICKUP_STAY_TIME.."s dentro do destino...")
        local ok = waitStayInside(player, ride.destPart, PICKUP_STAY_TIME)
        if not ok then
            RE_ServerToClient:FireClient(player, "Error", "Saiu da área antes do tempo.")
            return
        end

        RE_ServerToClient:FireClient(player, "RideComplete", "Corrida finalizada. Obrigado!")
        print("[UberServer] Corrida finalizada por", player.Name)
        clearRideForPlayer(player.UserId)

    else
        RE_ServerToClient:FireClient(player, "Error", "Ação desconhecida: "..tostring(action))
    end
end)

-- Limpeza quando jogador sai
Players.PlayerRemoving:Connect(function(player)
    clearRideForPlayer(player.UserId)
end)

print("[UberServer] Pronto. Sistema seguro carregado.")-- UberClient.lua (LocalScript)
-- Colocar em StarterPlayer > StarterPlayerScripts
-- GUI local: AutoAccept (cliente), solicitar teleporte, completar pickup/dropoff.
-- Ações sensíveis (teleporte/validação) são executadas no servidor.

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Aguarda a pasta criada pelo servidor
local uberFolder = ReplicatedStorage:WaitForChild("Uber")
local RE_RequestRide    = uberFolder:WaitForChild("RequestRide")
local RE_AcceptRide     = uberFolder:WaitForChild("AcceptRide")
local RE_ServerToClient = uberFolder:WaitForChild("ServerToClient")
local RE_RequestAction  = uberFolder:WaitForChild("RequestAction")

-- GUI simples
local screen = Instance.new("ScreenGui")
screen.Name = "UberGui"
screen.ResetOnSpawn = false
screen.Parent = playerGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 260, 0, 170)
frame.Position = UDim2.new(0, 10, 0, 60)
frame.BackgroundTransparency = 0.25
frame.BorderSizePixel = 1
frame.Parent = screen

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 28)
title.Position = UDim2.new(0,0,0,0)
title.BackgroundTransparency = 1
title.Text = "Menu Uber (Cliente)"
title.Font = Enum.Font.SourceSansBold
title.TextSize = 18
title.Parent = frame

local autoAcceptBtn = Instance.new("TextButton")
autoAcceptBtn.Size = UDim2.new(0, 220, 0, 30)
autoAcceptBtn.Position = UDim2.new(0, 20, 0, 36)
autoAcceptBtn.Text = "AutoAccept: OFF"
autoAcceptBtn.Parent = frame

local simReqBtn = Instance.new("TextButton")
simReqBtn.Size = UDim2.new(0, 220, 0, 28)
simReqBtn.Position = UDim2.new(0, 20, 0, 74)
simReqBtn.Text = "Simular pedido (teste)"
simReqBtn.Parent = frame

local tpPickupBtn = Instance.new("TextButton")
tpPickupBtn.Size = UDim2.new(0, 220, 0, 28)
tpPickupBtn.Position = UDim2.new(0, 20, 0, 110)
tpPickupBtn.Text = "Teleport -> Pickup (se permitido)"
tpPickupBtn.Parent = frame

local completePickupBtn = Instance.new("TextButton")
completePickupBtn.Size = UDim2.new(0, 220, 0, 28)
completePickupBtn.Position = UDim2.new(0, 20, 0, 146)
completePickupBtn.Text = "Completar Pickup"
completePickupBtn.Parent = frame

-- Estado local
local autoAccept = false
local lastPickupPos = nil
local lastDestPos = nil

autoAcceptBtn.MouseButton1Click:Connect(function()
    autoAccept = not autoAccept
    autoAcceptBtn.Text = "AutoAccept: " .. (autoAccept and "ON" or "OFF")
end)

-- Simular pedido (envia posições ao servidor)
simReqBtn.MouseButton1Click:Connect(function()
    local pickFolder = workspace:FindFirstChild("UberCheckpoints")
    local passengerPos, destPos
    if pickFolder then
        local p = pickFolder:FindFirstChild("Pickup1")
        local d = pickFolder:FindFirstChild("Destination1")
        if p then passengerPos = p.Position end
        if d then destPos = d.Position end
    end
    if not passengerPos and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        passengerPos = player.Character.HumanoidRootPart.Position + Vector3.new(0,0,20)
    end
    if not destPos and passengerPos then
        destPos = passengerPos + Vector3.new(0,0,60)
    end
    RE_RequestRide:FireServer(passengerPos, destPos)
end)

tpPickupBtn.MouseButton1Click:Connect(function()
    RE_RequestAction:FireServer("teleport", "pickup")
end)

completePickupBtn.MouseButton1Click:Connect(function()
    RE_RequestAction:FireServer("completePickup")
end)

-- Recebe eventos do servidor
RE_ServerToClient.OnClientEvent:Connect(function(action, payload)
    if action == "RideAssigned" then
        -- servidor diz que a corrida foi atribuída (payload contém passengerPosition, destinationPosition)
        local info = payload
        -- se AutoAccept ativado, responde com AcceptRide (o servidor criará checkpoints)
        if autoAccept then
            RE_AcceptRide:FireServer(info.passengerPosition, info.destinationPosition)
        else
            -- mostra notificação simples via print; usuário pode aceitar manualmente chamando AcceptRide
            print("[UberClient] Corrida atribuída. Use o botão Aceitar (ou ative AutoAccept).")
            -- Para facilitar testes, também chamamos AcceptRide se o jogador clicar no simReqBtn novamente,
            -- mas aqui apenas armazenamos a última posição e esperamos ação do jogador.
            lastPickupPos = info.passengerPosition
            lastDestPos   = info.destinationPosition
        end

    elseif action == "PickupCreated" then
        lastPickupPos = payload
        print("[UberClient] Pickup criado em:", payload)
        -- Se AutoAccept estava ON e servidor permite automação, podemos pedir teleporte automático.
        if autoAccept then
            -- solicita teleporte; o servidor decide se permite
            RE_RequestAction:FireServer("teleport", "pickup")
        end

    elseif action == "PickupDone" then
        lastDestPos = payload
        print("[UberClient] Passageiro pego! Destino:", payload)

    elseif action == "Teleported" then
        print("[UberClient] Teleportado para:", payload)

    elseif action == "Info" then
        print("[UberClient] Info:", payload)

    elseif action == "Error" then
        warn("[UberClient] Error:", payload)

    elseif action == "RideComplete" then
        print("[UberClient] "..tostring(payload))
        lastPickupPos = nil
        lastDestPos = nil

    else
        print("[UberClient] Mensagem desconhecida:", action, payload)
    end
end)

-- Quando o servidor manda para o cliente confirmar AcceptRide (opcional),
-- o cliente pode decidir aceitar (manual ou AutoAccept).
-- Para compatibilidade, tratamos AcceptRide incialmente do servidor via RE_ServerToClient:RideAssigned.
-- Porém, caso queira aceitar manualmente, você pode chamar RE_AcceptRide:FireServer(...) com posições.

print("[UberClient] Pronto.")```markdown
# Sistema Uber Seguro — Exemplo completo (uso no seu próprio Place)

Aviso importante:
- Use este sistema apenas em Places que você administra.
- Este exemplo foi escrito para executar ações sensíveis (teleporte, validações) NO SERVIDOR — isto reduz falsos-positivos em anti-cheats e é a prática correta.
- Não posso ajudar a contornar anti-cheats de jogos de terceiros.

O que inclui:
- ServerScriptService/UberServer.lua  (Script do servidor — obrigatório)
- StarterPlayerScripts/UberClient.lua  (LocalScript do cliente — obrigatório)

Instalação mínima:
1. Em ServerScriptService crie um Script chamado `UberServer.lua` e cole o conteúdo do arquivo de servidor.
2. Em StarterPlayer > StarterPlayerScripts crie um LocalScript chamado `UberClient.lua` e cole o conteúdo do arquivo de cliente.
3. (Opcional) Em Workspace crie uma Folder `UberCheckpoints` e adicione Parts nomeadas `Pickup1` e `Destination1` para testes. Se não existirem, o sistema usará posições relativas ao jogador.
4. Rode o jogo em Roblox Studio (Play — Server + Player) e verifique o Output do Server e do Client.

Como funciona (resumido):
- O cliente pede uma simulação de corrida (RequestRide) ou recebe uma atribuição do servidor.
- Todo teleporte e todas as validações de ficar dentro do checkpoint por X segundos são feitas no servidor.
- Teleporte tem delay configurável e cooldown para evitar envios repetidos.
- AutoAccept existe no cliente, mas o servidor só permite automações quando em Studio ou para userIds incluídos na whitelist (configurável).

Personalização:
- Ajuste as constantes no script do servidor (PICKUP_STAY_TIME, TELEPORT_DELAY, TELEPORT_COOLDOWN, etc).
- Coloque seu UserId na tabela ALLOWED_AUTOMATION_USERIDS no servidor se quiser autorizar automações fora do Studio (apenas para desenvolvimento/testes).

Se quiser, eu posso:
- Incluir efeitos visuais no teleporte (fade/partículas) — feito no servidor.
- Adicionar logs mais detalhados ou salvar histórico de corridas.
- Fazer o GUI do cliente mais elaborado (imagens, ícones).
Diga qual melhoria prefere.
```
