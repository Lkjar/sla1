-- ========================================
-- PAINEL ADMINISTRATIVO ROBLOX - SCRIPT ÚNICO
-- ========================================

-- ========================================
-- SERVER SCRIPT (ServerScriptService)
-- ========================================

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TeleportService = game:GetService("TeleportService")
local Lighting = game:GetService("Lighting")
local SoundService = game:GetService("SoundService")

-- Criar RemoteEvent
local adminRemote = Instance.new("RemoteEvent")
adminRemote.Name = "AdminRemote"
adminRemote.Parent = ReplicatedStorage

-- Encontrar jogador por nome parcial
local function findPlayer(name)
    name = string.lower(name)
    for _, player in ipairs(Players:GetPlayers()) do
        if string.lower(player.Name):sub(1, #name) == name then
            return player
        end
    end
    return nil
end

-- Comandos administrativos
local commands = {
    ["kick"] = function(admin, targetName, reason)
        local target = findPlayer(targetName)
        if target then
            target:Kick(reason or "Você foi kickado por um administrador")
            return "Jogador " .. target.Name .. " foi kickado"
        end
        return "Jogador não encontrado"
    end,
    
    ["ban"] = function(admin, targetName, reason)
        local target = findPlayer(targetName)
        if target then
            target:Kick("BANIDO: " .. (reason or "Sem motivo especificado"))
            return "Jogador " .. target.Name .. " foi banido"
        end
        return "Jogador não encontrado"
    end,
    
    ["tp"] = function(admin, targetName, destinationName)
        local target = findPlayer(targetName)
        local destination = findPlayer(destinationName)
        if target and destination and target.Character and destination.Character then
            if target.Character:FindFirstChild("HumanoidRootPart") and destination.Character:FindFirstChild("HumanoidRootPart") then
                target.Character.HumanoidRootPart.CFrame = destination.Character.HumanoidRootPart.CFrame
                return target.Name .. " foi teletransportado para " .. destination.Name
            end
        end
        return "Erro: Jogadores não encontrados ou sem personagem"
    end,
    
    ["bring"] = function(admin, targetName)
        local target = findPlayer(targetName)
        if target and admin.Character and target.Character then
            if target.Character:FindFirstChild("HumanoidRootPart") and admin.Character:FindFirstChild("HumanoidRootPart") then
                target.Character.HumanoidRootPart.CFrame = admin.Character.HumanoidRootPart.CFrame
                return target.Name .. " foi trazido até você"
            end
        end
        return "Erro: Jogador não encontrado ou sem personagem"
    end,
    
    ["goto"] = function(admin, targetName)
        local target = findPlayer(targetName)
        if target and admin.Character and target.Character then
            if admin.Character:FindFirstChild("HumanoidRootPart") and target.Character:FindFirstChild("HumanoidRootPart") then
                admin.Character.HumanoidRootPart.CFrame = target.Character.HumanoidRootPart.CFrame
                return "Você foi teletransportado para " .. target.Name
            end
        end
        return "Erro: Jogador não encontrado ou sem personagem"
    end,
    
    ["kill"] = function(admin, targetName)
        local target = findPlayer(targetName)
        if target and target.Character then
            local humanoid = target.Character:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.Health = 0
                return target.Name .. " foi eliminado"
            end
        end
        return "Jogador não encontrado ou sem personagem"
    end,
    
    ["heal"] = function(admin, targetName)
        local target = findPlayer(targetName)
        if target and target.Character then
            local humanoid = target.Character:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.Health = humanoid.MaxHealth
                return target.Name .. " foi curado"
            end
        end
        return "Jogador não encontrado ou sem personagem"
    end,
    
    ["speed"] = function(admin, targetName, speedValue)
        local target = findPlayer(targetName)
        local speed = tonumber(speedValue) or 16
        if target and target.Character then
            local humanoid = target.Character:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.WalkSpeed = speed
                return target.Name .. " teve a velocidade alterada para " .. speed
            end
        end
        return "Jogador não encontrado ou sem personagem"
    end,
    
    ["jump"] = function(admin, targetName, jumpValue)
        local target = findPlayer(targetName)
        local jump = tonumber(jumpValue) or 50
        if target and target.Character then
            local humanoid = target.Character:FindFirstChild("Humanoid")
            if humanoid then
                humanoid.JumpPower = jump
                return target.Name .. " teve o pulo alterado para " .. jump
            end
        end
        return "Jogador não encontrado ou sem personagem"
    end,
    
    ["shutdown"] = function(admin)
        for _, player in ipairs(Players:GetPlayers()) do
            player:Kick("Servidor sendo reiniciado por um administrador")
        end
        return "Servidor desligado"
    end
}

-- Processar comandos recebidos (SEM WHITELIST - TODOS PODEM USAR)
adminRemote.OnServerEvent:Connect(function(player, command, ...)
    local args = {...}
    if commands[command] then
        local result = commands[command](player, unpack(args))
        adminRemote:FireClient(player, "result", result)
    else
        adminRemote:FireClient(player, "result", "Comando não encontrado")
    end
end)

-- Enviar interface para TODOS os jogadores quando entrarem
Players.PlayerAdded:Connect(function(player)
    wait(1) -- Esperar o jogador carregar
    adminRemote:FireClient(player, "showUI")
end)

-- ========================================
-- LOCAL SCRIPT (StarterPlayerScripts)
-- Coloque este código em um LocalScript separado
-- ========================================


local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Esperar RemoteEvent
local adminRemote = ReplicatedStorage:WaitForChild("AdminRemote")

-- Variáveis da UI
local screenGui
local mainFrame
local isUIVisible = false

-- Criar interface
local function createUI()
    if screenGui then
        screenGui:Destroy()
    end
    
    -- ScreenGui principal
    screenGui = Instance.new("ScreenGui")
    screenGui.Name = "AdminPanel"
    screenGui.ResetOnSpawn = false
    screenGui.Parent = playerGui
    
    -- Frame principal
    mainFrame = Instance.new("Frame")
    mainFrame.Name = "MainFrame"
    mainFrame.Size = UDim2.new(0, 500, 0, 600)
    mainFrame.Position = UDim2.new(0.5, -250, 0.5, -300)
    mainFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    mainFrame.BorderSizePixel = 0
    mainFrame.Parent = screenGui
    
    -- Adicionar bordas arredondadas
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = mainFrame
    
    -- Sombra
    local shadow = Instance.new("Frame")
    shadow.Size = UDim2.new(1, 10, 1, 10)
    shadow.Position = UDim2.new(0, -5, 0, -5)
    shadow.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    shadow.BackgroundTransparency = 0.8
    shadow.ZIndex = mainFrame.ZIndex - 1
    shadow.Parent = mainFrame
    
    local shadowCorner = Instance.new("UICorner")
    shadowCorner.CornerRadius = UDim.new(0, 12)
    shadowCorner.Parent = shadow
    
    -- Título
    local title = Instance.new("TextLabel")
    title.Name = "Title"
    title.Size = UDim2.new(1, 0, 0, 50)
    title.Position = UDim2.new(0, 0, 0, 0)
    title.BackgroundColor3 = Color3.fromRGB(50, 130, 250)
    title.BorderSizePixel = 0
    title.Text = "🛡️ PAINEL ADMINISTRATIVO"
    title.TextColor3 = Color3.fromRGB(255, 255, 255)
    title.TextScaled = true
    title.Font = Enum.Font.SourceSansBold
    title.Parent = mainFrame
    
    local titleCorner = Instance.new("UICorner")
    titleCorner.CornerRadius = UDim.new(0, 12)
    titleCorner.Parent = title
    
    -- Botão fechar
    local closeBtn = Instance.new("TextButton")
    closeBtn.Name = "CloseButton"
    closeBtn.Size = UDim2.new(0, 30, 0, 30)
    closeBtn.Position = UDim2.new(1, -40, 0, 10)
    closeBtn.BackgroundColor3 = Color3.fromRGB(255, 60, 60)
    closeBtn.BorderSizePixel = 0
    closeBtn.Text = "×"
    closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
    closeBtn.TextScaled = true
    closeBtn.Font = Enum.Font.SourceSansBold
    closeBtn.Parent = mainFrame
    
    local closeBtnCorner = Instance.new("UICorner")
    closeBtnCorner.CornerRadius = UDim.new(0, 6)
    closeBtnCorner.Parent = closeBtn
    
    -- ScrollingFrame para comandos
    local scrollFrame = Instance.new("ScrollingFrame")
    scrollFrame.Name = "CommandsFrame"
    scrollFrame.Size = UDim2.new(1, -20, 1, -120)
    scrollFrame.Position = UDim2.new(0, 10, 0, 60)
    scrollFrame.BackgroundTransparency = 1
    scrollFrame.BorderSizePixel = 0
    scrollFrame.ScrollBarThickness = 6
    scrollFrame.Parent = mainFrame
    
    -- Layout para comandos
    local listLayout = Instance.new("UIListLayout")
    listLayout.Padding = UDim.new(0, 5)
    listLayout.SortOrder = Enum.SortOrder.LayoutOrder
    listLayout.Parent = scrollFrame
    
    -- Comandos disponíveis
    local commandsData = {
        {name = "Kick", desc = "Expulsar jogador", params = {"Nome do jogador", "Motivo (opcional)"}},
        {name = "Ban", desc = "Banir jogador", params = {"Nome do jogador", "Motivo (opcional)"}},
        {name = "TP", desc = "Teleportar jogador A para B", params = {"Jogador A", "Jogador B"}},
        {name = "Bring", desc = "Trazer jogador até você", params = {"Nome do jogador"}},
        {name = "Goto", desc = "Ir até o jogador", params = {"Nome do jogador"}},
        {name = "Kill", desc = "Eliminar jogador", params = {"Nome do jogador"}},
        {name = "Heal", desc = "Curar jogador", params = {"Nome do jogador"}},
        {name = "Speed", desc = "Alterar velocidade", params = {"Nome do jogador", "Velocidade"}},
        {name = "Jump", desc = "Alterar pulo", params = {"Nome do jogador", "Força do pulo"}},
        {name = "Shutdown", desc = "Desligar servidor", params = {}}
    }
    
    -- Criar interface para cada comando
    for i, cmdData in ipairs(commandsData) do
        local cmdFrame = Instance.new("Frame")
        cmdFrame.Name = "Command" .. i
        cmdFrame.Size = UDim2.new(1, 0, 0, 100)
        cmdFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
        cmdFrame.BorderSizePixel = 0
        cmdFrame.Parent = scrollFrame
        
        local cmdCorner = Instance.new("UICorner")
        cmdCorner.CornerRadius = UDim.new(0, 8)
        cmdCorner.Parent = cmdFrame
        
        -- Nome do comando
        local cmdName = Instance.new("TextLabel")
        cmdName.Size = UDim2.new(0.3, 0, 0.4, 0)
        cmdName.Position = UDim2.new(0, 10, 0, 5)
        cmdName.BackgroundTransparency = 1
        cmdName.Text = cmdData.name
        cmdName.TextColor3 = Color3.fromRGB(100, 200, 255)
        cmdName.TextScaled = true
        cmdName.Font = Enum.Font.SourceSansBold
        cmdName.TextXAlignment = Enum.TextXAlignment.Left
        cmdName.Parent = cmdFrame
        
        -- Descrição
        local cmdDesc = Instance.new("TextLabel")
        cmdDesc.Size = UDim2.new(0.7, -20, 0.4, 0)
        cmdDesc.Position = UDim2.new(0.3, 0, 0, 5)
        cmdDesc.BackgroundTransparency = 1
        cmdDesc.Text = cmdData.desc
        cmdDesc.TextColor3 = Color3.fromRGB(200, 200, 200)
        cmdDesc.TextScaled = true
        cmdDesc.Font = Enum.Font.SourceSans
        cmdDesc.TextXAlignment = Enum.TextXAlignment.Left
        cmdDesc.Parent = cmdFrame
        
        -- Campos de entrada e botão
        local inputFrames = {}
        for j, paramName in ipairs(cmdData.params) do
            local input = Instance.new("TextBox")
            input.Size = UDim2.new(0.25, -5, 0.4, 0)
            input.Position = UDim2.new((j-1) * 0.25, 10, 0.5, 5)
            input.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
            input.BorderSizePixel = 0
            input.PlaceholderText = paramName
            input.Text = ""
            input.TextColor3 = Color3.fromRGB(255, 255, 255)
            input.TextScaled = true
            input.Font = Enum.Font.SourceSans
            input.Parent = cmdFrame
            
            local inputCorner = Instance.new("UICorner")
            inputCorner.CornerRadius = UDim.new(0, 4)
            inputCorner.Parent = input
            
            table.insert(inputFrames, input)
        end
        
        -- Botão executar
        local executeBtn = Instance.new("TextButton")
        local btnWidth = #cmdData.params > 0 and 0.2 or 1
        local btnPosX = #cmdData.params > 0 and 0.75 or 0
        executeBtn.Size = UDim2.new(btnWidth, -10, 0.4, 0)
        executeBtn.Position = UDim2.new(btnPosX, 5, 0.5, 5)
        executeBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 60)
        executeBtn.BorderSizePixel = 0
        executeBtn.Text = "EXECUTAR"
        executeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
        executeBtn.TextScaled = true
        executeBtn.Font = Enum.Font.SourceSansBold
        executeBtn.Parent = cmdFrame
        
        local executeBtnCorner = Instance.new("UICorner")
        executeBtnCorner.CornerRadius = UDim.new(0, 4)
        executeBtnCorner.Parent = executeBtn
        
        -- Funcionalidade do botão
        executeBtn.MouseButton1Click:Connect(function()
            local args = {}
            for _, inputFrame in ipairs(inputFrames) do
                table.insert(args, inputFrame.Text)
            end
            
            -- Enviar comando para o servidor
            adminRemote:FireServer(string.lower(cmdData.name), unpack(args))
            
            -- Limpar campos
            for _, inputFrame in ipairs(inputFrames) do
                inputFrame.Text = ""
            end
        end)
        
        -- Efeito hover
        executeBtn.MouseEnter:Connect(function()
            executeBtn.BackgroundColor3 = Color3.fromRGB(80, 220, 80)
        end)
        
        executeBtn.MouseLeave:Connect(function()
            executeBtn.BackgroundColor3 = Color3.fromRGB(60, 200, 60)
        end)
    end
    
    -- Área de resultados
    local resultFrame = Instance.new("Frame")
    resultFrame.Size = UDim2.new(1, -20, 0, 40)
    resultFrame.Position = UDim2.new(0, 10, 1, -50)
    resultFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
    resultFrame.BorderSizePixel = 0
    resultFrame.Parent = mainFrame
    
    local resultCorner = Instance.new("UICorner")
    resultCorner.CornerRadius = UDim.new(0, 6)
    resultCorner.Parent = resultFrame
    
    local resultLabel = Instance.new("TextLabel")
    resultLabel.Name = "ResultLabel"
    resultLabel.Size = UDim2.new(1, -10, 1, 0)
    resultLabel.Position = UDim2.new(0, 5, 0, 0)
    resultLabel.BackgroundTransparency = 1
    resultLabel.Text = "Pronto para executar comandos..."
    resultLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
    resultLabel.TextScaled = true
    resultLabel.Font = Enum.Font.SourceSans
    resultLabel.TextXAlignment = Enum.TextXAlignment.Left
    resultLabel.Parent = resultFrame
    
    -- Atualizar tamanho do scroll
    scrollFrame.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y)
    listLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        scrollFrame.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y)
    end)
    
    -- Funcionalidade do botão fechar
    closeBtn.MouseButton1Click:Connect(function()
        toggleUI()
    end)
    
    -- Inicialmente escondido
    mainFrame.Visible = false
end

-- Função para mostrar/esconder UI
function toggleUI()
    if not screenGui then return end
    
    isUIVisible = not isUIVisible
    mainFrame.Visible = isUIVisible
    
    if isUIVisible then
        -- Animação de entrada
        mainFrame.Size = UDim2.new(0, 0, 0, 0)
        local tween = TweenService:Create(mainFrame, 
            TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
            {Size = UDim2.new(0, 500, 0, 600)}
        )
        tween:Play()
    end
end

-- Receber mensagens do servidor
adminRemote.OnClientEvent:Connect(function(action, data)
    if action == "showUI" then
        createUI()
    elseif action == "result" then
        if screenGui then
            local resultLabel = screenGui.MainFrame:FindFirstChild("ResultLabel", true)
            if resultLabel then
                resultLabel.Text = data
                resultLabel.TextColor3 = Color3.fromRGB(100, 255, 100)
                
                -- Voltar cor normal após 3 segundos
                wait(3)
                resultLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
            end
        end
    end
end)

-- Tecla de atalho para abrir/fechar (F4)
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.F4 and screenGui then
        toggleUI()
    end
end)
