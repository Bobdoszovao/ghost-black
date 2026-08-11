-- ============================================
-- 👻 GHOST BLACK - AIMBOT + ESP
-- Tema: Preto e Vermelho com detalhes elegantes
-- Tecla: INSERT para abrir/fechar o menu
-- ============================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera
local Mouse = LocalPlayer:GetMouse()

-- ============================================
-- 📋 CONFIGURAÇÕES DO GHOST BLACK
-- ============================================
local Config = {
    -- AIMBOT
    AimbotEnabled = false,
    AimbotKey = Enum.KeyCode.LeftControl,
    Range = 200,
    FOV = 120,
    Smoothness = 0.08,
    AimPart = "HumanoidRootPart", -- ou "Head"
    
    -- ESP
    ESPEnabled = true,
    ShowBoxes = true,
    ShowNames = true,
    ShowHealth = true,
    ShowDistance = true,
    ShowLines = true,
    TeamCheck = false, -- true = só mostra inimigos
    
    -- CORES (Tema Ghost Black)
    MainColor = Color3.fromRGB(255, 0, 0),      -- Vermelho vibrante
    SecondaryColor = Color3.fromRGB(0, 0, 0),   -- Preto
    AccentColor = Color3.fromRGB(180, 0, 0),    -- Vermelho escuro
    TextColor = Color3.fromRGB(255, 255, 255),  -- Branco
    OutlineColor = Color3.fromRGB(0, 0, 0),     -- Preto
    
    -- FOV
    ShowFOV = true,
    FOVColor = Color3.fromRGB(255, 0, 0),
    FOVTransparency = 0.3,
}

-- ============================================
-- 🎯 SISTEMA DE MENU (Abrir/Fechar com INSERT)
-- ============================================
local MenuOpen = false
local MenuGUI = nil

local function CreateMenu()
    -- Destroi menu antigo se existir
    if MenuGUI then MenuGUI:Destroy() end
    
    MenuGUI = Instance.new("ScreenGui")
    MenuGUI.Name = "GhostBlackMenu"
    MenuGUI.Parent = LocalPlayer.PlayerGui
    
    -- Fundo Principal
    local mainFrame = Instance.new("Frame")
    mainFrame.Size = UDim2.new(0, 350, 0, 500)
    mainFrame.Position = UDim2.new(0.5, -175, 0.5, -250)
    mainFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
    mainFrame.BackgroundTransparency = 0.05
    mainFrame.BorderSizePixel = 0
    mainFrame.Parent = MenuGUI
    
    -- Borda Vermelha
    local border = Instance.new("Frame")
    border.Size = UDim2.new(1, 4, 1, 4)
    border.Position = UDim2.new(0, -2, 0, -2)
    border.BackgroundColor3 = Config.MainColor
    border.BorderSizePixel = 0
    border.Parent = mainFrame
    
    -- Título
    local title = Instance.new("TextLabel")
    title.Size = UDim2.new(1, 0, 0, 50)
    title.BackgroundTransparency = 1
    title.Text = "👻 GHOST BLACK"
    title.TextColor3 = Config.MainColor
    title.TextScaled = true
    title.Font = Enum.Font.GothamBold
    title.Parent = mainFrame
    
    -- Subtítulo
    local subtitle = Instance.new("TextLabel")
    subtitle.Size = UDim2.new(1, 0, 0, 30)
    subtitle.Position = UDim2.new(0, 0, 0, 45)
    subtitle.BackgroundTransparency = 1
    subtitle.Text = "Sistema de Mira e Detecção"
    subtitle.TextColor3 = Config.TextColor
    subtitle.TextSize = 14
    subtitle.Font = Enum.Font.Gotham
    subtitle.Parent = mainFrame
    
    -- ========================================
    -- FUNÇÕES PARA CRIAR OS BOTÕES
    -- ========================================
    local function createToggle(labelText, configKey, yPos)
        local container = Instance.new("Frame")
        container.Size = UDim2.new(0, 300, 0, 40)
        container.Position = UDim2.new(0.5, -150, 0, yPos)
        container.BackgroundTransparency = 1
        container.Parent = mainFrame
        
        local label = Instance.new("TextLabel")
        label.Size = UDim2.new(0, 200, 1, 0)
        label.BackgroundTransparency = 1
        label.Text = labelText
        label.TextColor3 = Config.TextColor
        label.TextSize = 16
        label.TextXAlignment = Enum.TextXAlignment.Left
        label.Font = Enum.Font.Gotham
        label.Parent = container
        
        local toggle = Instance.new("TextButton")
        toggle.Size = UDim2.new(0, 60, 1, -4)
        toggle.Position = UDim2.new(1, -60, 0.5, 0)
        toggle.BackgroundColor3 = Config[configKey] and Config.MainColor or Config.SecondaryColor
        toggle.BorderSizePixel = 0
        toggle.Text = Config[configKey] and "ON" or "OFF"
        toggle.TextColor3 = Config.TextColor
        toggle.TextSize = 14
        toggle.Font = Enum.Font.GothamBold
        toggle.Parent = container
        
        -- Arredondar botão
        local corner = Instance.new("UICorner")
        corner.CornerRadius = UDim.new(0, 4)
        corner.Parent = toggle
        
        toggle.MouseButton1Click:Connect(function()
            Config[configKey] = not Config[configKey]
            toggle.BackgroundColor3 = Config[configKey] and Config.MainColor or Config.SecondaryColor
            toggle.Text = Config[configKey] and "ON" or "OFF"
        end)
    end
    
    -- ========================================
    -- CRIANDO OS BOTÕES DO MENU
    -- ========================================
    createToggle("🎯 Aimbot", "AimbotEnabled", 100)
    createToggle("📦 Boxes", "ShowBoxes", 150)
    createToggle("📛 Nomes", "ShowNames", 200)
    createToggle("❤️ Saúde", "ShowHealth", 250)
    createToggle("📏 Distância", "ShowDistance", 300)
    createToggle("〰️ Linhas", "ShowLines", 350)
    createToggle("👁️ FOV", "ShowFOV", 400)
    
    -- ========================================
    -- BOTÃO FECHAR
    -- ========================================
    local closeBtn = Instance.new("TextButton")
    closeBtn.Size = UDim2.new(0, 100, 0, 35)
    closeBtn.Position = UDim2.new(0.5, -50, 0, 455)
    closeBtn.BackgroundColor3 = Config.MainColor
    closeBtn.BorderSizePixel = 0
    closeBtn.Text = "FECHAR [X]"
    closeBtn.TextColor3 = Config.TextColor
    closeBtn.TextSize = 16
    closeBtn.Font = Enum.Font.GothamBold
    closeBtn.Parent = mainFrame
    
    local closeCorner = Instance.new("UICorner")
    closeCorner.CornerRadius = UDim.new(0, 4)
    closeCorner.Parent = closeBtn
    
    closeBtn.MouseButton1Click:Connect(function()
        MenuOpen = false
        if MenuGUI then MenuGUI:Destroy() end
    end)
end

-- ============================================
-- ⌨️ TECLA INSERT PARA ABRIR/FECHAR
-- ============================================
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    
    if input.KeyCode == Enum.KeyCode.Insert then
        MenuOpen = not MenuOpen
        
        if MenuOpen then
            CreateMenu()
        else
            if MenuGUI then MenuGUI:Destroy() end
        end
    end
end)

-- ============================================
-- 🎯 AIMBOT SYSTEM
-- ============================================
local function FindClosestTarget()
    local bestTarget = nil
    local bestScore = math.huge
    local cameraPos = Camera.CFrame.Position
    local cameraLook = Camera.CFrame.LookVector
    
    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        
        local character = player.Character
        if not character then continue end
        
        local hrp = character:FindFirstChild(Config.AimPart)
        if not hrp then continue end
        
        local targetPos = hrp.Position
        local distance = (targetPos - cameraPos).Magnitude
        
        if distance > Config.Range then continue end
        
        local direction = (targetPos - cameraPos).Unit
        local dot = cameraLook:Dot(direction)
        local angle = math.deg(math.acos(dot))
        
        if angle > Config.FOV then continue end
        
        local score = distance * (1 + angle / Config.FOV * 0.5)
        
        if score < bestScore then
            bestScore = score
            bestTarget = targetPos
        end
    end
    
    return bestTarget
end

-- ============================================
-- 👁️ ESP SYSTEM (Desenho na Tela)
-- ============================================
local ESPObjects = {}

local function CreateESP()
    -- Limpa ESP antigo
    for _, obj in pairs(ESPObjects) do
        if obj and obj.Parent then obj:Destroy() end
    end
    ESPObjects = {}
    
    for _, player in ipairs(Players:GetPlayers()) do
        if player == LocalPlayer then continue end
        
        local character = player.Character
        if not character then continue end
        
        local hrp = character:FindFirstChild("HumanoidRootPart")
        local head = character:FindFirstChild("Head")
        if not hrp or not head then continue end
        
        local humanoid = character:FindFirstChild("Humanoid")
        if not humanoid then continue end
        
        -- ========================================
        -- 📦 BOX ESP
        -- ========================================
        if Config.ShowBoxes then
            local box = Instance.new("BoxHandleAdornment")
            box.Size = Vector3.new(3, 5, 1.5)
            box.Adornee = hrp
            box.AlwaysOnTop = true
            box.ZIndex = 0
            box.Transparency = 0.5
            box.Color3 = Config.MainColor
            box.Parent = character
            
            -- Borda preta (outline)
            local outline = Instance.new("BoxHandleAdornment")
            outline.Size = Vector3.new(3.2, 5.2, 1.7)
            outline.Adornee = hrp
            outline.AlwaysOnTop = true
            outline.ZIndex = 0
            outline.Transparency = 0.7
            outline.Color3 = Config.SecondaryColor
            outline.Parent = character
            
            table.insert(ESPObjects, box)
            table.insert(ESPObjects, outline)
        end
        
        -- ========================================
        -- 📛 NOME ESP
        -- ========================================
        if Config.ShowNames then
            local nameGui = Instance.new("BillboardGui")
            nameGui.Size = UDim2.new(0, 200, 0, 40)
            nameGui.Adornee = head
            nameGui.StudsOffset = Vector3.new(0, 2.5, 0)
            nameGui.AlwaysOnTop = true
            nameGui.Parent = character
            
            local nameLabel = Instance.new("TextLabel")
            nameLabel.Size = UDim2.new(1, 0, 1, 0)
            nameLabel.BackgroundTransparency = 1
            nameLabel.Text = player.Name
            nameLabel.TextColor3 = Config.MainColor
            nameLabel.TextScaled = true
            nameLabel.Font = Enum.Font.GothamBold
            nameLabel.TextStrokeColor3 = Config.SecondaryColor
            nameLabel.TextStrokeTransparency = 0.3
            nameLabel.Parent = nameGui
            
            table.insert(ESPObjects, nameGui)
        end
        
        -- ========================================
        -- ❤️ BARRA DE VIDA
        -- ========================================
        if Config.ShowHealth then
            local healthGui = Instance.new("BillboardGui")
            healthGui.Size = UDim2.new(0, 100, 0, 10)
            healthGui.Adornee = head
            healthGui.StudsOffset = Vector3.new(0, -1.5, 0)
            healthGui.AlwaysOnTop = true
            healthGui.Parent = character
            
            local bg = Instance.new("Frame")
            bg.Size = UDim2.new(1, 0, 1, 0)
            bg.BackgroundColor3 = Config.SecondaryColor
            bg.BackgroundTransparency = 0.5
            bg.BorderSizePixel = 0
            bg.Parent = healthGui
            
            local fill = Instance.new("Frame")
            fill.Size = UDim2.new(humanoid.Health / humanoid.MaxHealth, 0, 1, 0)
            fill.BackgroundColor3 = humanoid.Health > 50 and Config.MainColor or Config.AccentColor
            fill.BorderSizePixel = 0
            fill.Parent = bg
            
            -- Atualiza a barra de vida
            humanoid.HealthChanged:Connect(function(newHealth)
                fill.Size = UDim2.new(newHealth / humanoid.MaxHealth, 0, 1, 0)
                fill.BackgroundColor3 = newHealth > 50 and Config.MainColor or Config.AccentColor
            end)
            
            table.insert(ESPObjects, healthGui)
        end
        
        -- ========================================
        -- 📏 DISTÂNCIA
        -- ========================================
        if Config.ShowDistance then
            local distGui = Instance.new("BillboardGui")
            distGui.Size = UDim2.new(0, 100, 0, 30)
            distGui.Adornee = head
            distGui.StudsOffset = Vector3.new(0, -2.8, 0)
            distGui.AlwaysOnTop = true
            distGui.Parent = character
            
            local distLabel = Instance.new("TextLabel")
            distLabel.Size = UDim2.new(1, 0, 1, 0)
            distLabel.BackgroundTransparency = 1
            distLabel.Text = string.format("%.0fm", (hrp.Position - Camera.CFrame.Position).Magnitude)
            distLabel.TextColor3 = Config.TextColor
            distLabel.TextScaled = true
            distLabel.Font = Enum.Font.Gotham
            distLabel.TextStrokeColor3 = Config.SecondaryColor
            distLabel.TextStrokeTransparency = 0.3
            distLabel.Parent = distGui
            
            table.insert(ESPObjects, distGui)
        end
        
        -- ========================================
        -- 〰️ LINHA ATÉ O JOGADOR
        -- ========================================
        if Config.ShowLines then
            local line = Instance.new("SelectionBox")
            line.Adornee = hrp
            line.Color3 = Config.MainColor
            line.Transparency = 0.7
            line.LineThickness = 0.1
            line.Parent = character
            
            table.insert(ESPObjects, line)
        end
    end
end

-- ============================================
-- 🔄 ATUALIZA ESP A CADA SEGUNDO
-- ============================================
task.spawn(function()
    while task.wait(0.5) do
        if Config.ESPEnabled then
            CreateESP()
        else
            -- Limpa ESP se desativado
            for _, obj in pairs(ESPObjects) do
                if obj and obj.Parent then obj:Destroy() end
            end
            ESPObjects = {}
        end
    end
end)

-- ============================================
-- 🎯 LOOP PRINCIPAL (Aimbot + FOV)
-- ============================================
RunService.RenderStepped:Connect(function()
    -- ========================================
    -- AIMBOT
    -- ========================================
    if Config.AimbotEnabled and UserInputService:IsKeyDown(Config.AimbotKey) then
        local target = FindClosestTarget()
        if target then
            local newCFrame = CFrame.lookAt(Camera.CFrame.Position, target)
            Camera.CFrame = Camera.CFrame:Lerp(newCFrame, Config.Smoothness)
        end
    end
    
    -- ========================================
    -- 👁️ FOV CIRCLE (Círculo na Tela)
    -- ========================================
    if Config.ShowFOV then
        -- Desenha o círculo do FOV na tela
        local centerX = Mouse.X
        local centerY = Mouse.Y
        local radius = (Config.FOV / 180) * 200
        
        -- Usa um Frame com borda arredondada para simular o círculo
        local fovCircle = LocalPlayer.PlayerGui:FindFirstChild("FOVCircle")
        if not fovCircle then
            fovCircle = Instance.new("Frame")
            fovCircle.Name = "FOVCircle"
            fovCircle.Size = UDim2.new(0, radius * 2, 0, radius * 2)
            fovCircle.Position = UDim2.new(0, centerX - radius, 0, centerY - radius)
            fovCircle.BackgroundTransparency = 1
            fovCircle.BorderSizePixel = 2
            fovCircle.BorderColor3 = Config.FOVColor
            fovCircle.BackgroundColor3 = Config.FOVColor
            fovCircle.BackgroundTransparency = Config.FOVTransparency
            fovCircle.ZIndex = 999
            fovCircle.Parent = LocalPlayer.PlayerGui
            
            local corner = Instance.new("UICorner")
            corner.CornerRadius = UDim.new(1, 0)
            corner.Parent = fovCircle
        else
            -- Atualiza posição e tamanho
            fovCircle.Size = UDim2.new(0, radius * 2, 0, radius * 2)
            fovCircle.Position = UDim2.new(0, centerX - radius, 0, centerY - radius)
            fovCircle.BorderColor3 = Config.FOVColor
            fovCircle.BackgroundColor3 = Config.FOVColor
            fovCircle.BackgroundTransparency = Config.FOVTransparency
            
            -- Atualiza o corner radius se mudar
            local corner = fovCircle:FindFirstChild("UICorner")
            if corner then
                corner.CornerRadius = UDim.new(1, 0)
            end
        end
    else
        -- Remove o FOV se desativado
        local fovCircle = LocalPlayer.PlayerGui:FindFirstChild("FOVCircle")
        if fovCircle then fovCircle:Destroy() end
    end
end)

-- ============================================
-- 💀 LIMPEZA AO SAIR
-- ============================================
LocalPlayer.CharacterRemoving:Connect(function()
    for _, obj in pairs(ESPObjects) do
        if obj and obj.Parent then obj:Destroy() end
    end
    ESPObjects = {}
end)

print("👻 GHOST BLACK carregado com sucesso!")
print("⌨️ Pressione INSERT para abrir o menu")
print("🎯 Segure LEFT CONTROL para ativar o aimbot")
print("👁️ ESP ativo com tema Preto e Vermelho")
