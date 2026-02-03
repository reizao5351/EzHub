-- ═══════════════════════════════════════════════════════
--  BLOX FRUITS ULTRA FARM V4.0
--  Sistema completamente refeito e otimizado
-- ═══════════════════════════════════════════════════════

repeat wait() until game:IsLoaded()

-- Proteção contra execução dupla
if _G.BloxFarmLoaded then
    game:GetService("CoreGui"):FindFirstChild("BloxUltraFarm"):Destroy()
end
_G.BloxFarmLoaded = true

-- ═══════════════════════════════════════════════════════
-- VARIÁVEIS E SERVIÇOS
-- ═══════════════════════════════════════════════════════

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local VirtualInputManager = game:GetService("VirtualInputManager")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local RemoteFunction = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("CommF_")

-- Configurações globais
getgenv().Settings = {
    Farm = {
        Enabled = false,
        Mode = "Quest"
    },
    Combat = {
        FastAttack = false,
        AutoHaki = false,
        Distance = 18
    },
    Misc = {
        BringMob = false,
        NoClip = false,
        RemoveNotifications = true
    }
}

-- ═══════════════════════════════════════════════════════
-- ANTI-AFK
-- ═══════════════════════════════════════════════════════

local vu = game:GetService("VirtualUser")
Player.Idled:Connect(function()
    vu:Button2Down(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
    wait(1)
    vu:Button2Up(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
end)

-- ═══════════════════════════════════════════════════════
-- SISTEMA DE QUESTS
-- ═══════════════════════════════════════════════════════

local QuestData = {
    -- First Sea (1-700)
    {LvMin = 1, LvMax = 9, Mob = "Bandit", Quest = "BanditQuest1", QuestLv = 1, CFrameQuest = CFrame.new(1059.37, 16.55, 1550.4), CFrameMon = CFrame.new(1199, 52, 1536)},
    {LvMin = 10, LvMax = 14, Mob = "Monkey", Quest = "JungleQuest", QuestLv = 1, CFrameQuest = CFrame.new(-1598.08, 35.55, 153.38), CFrameMon = CFrame.new(-1448, 50, 63)},
    {LvMin = 15, LvMax = 29, Mob = "Gorilla", Quest = "JungleQuest", QuestLv = 2, CFrameQuest = CFrame.new(-1598.08, 35.55, 153.38), CFrameMon = CFrame.new(-1129, 40, -525)},
    {LvMin = 30, LvMax = 39, Mob = "Pirate", Quest = "BuggyQuest1", QuestLv = 1, CFrameQuest = CFrame.new(-1141.07, 4.10, 3831.5), CFrameMon = CFrame.new(-1201, 40, 3857)},
    {LvMin = 40, LvMax = 59, Mob = "Brute", Quest = "BuggyQuest1", QuestLv = 2, CFrameQuest = CFrame.new(-1141.07, 4.10, 3831.5), CFrameMon = CFrame.new(-1140, 15, 4294)},
    {LvMin = 60, LvMax = 74, Mob = "Desert Bandit", Quest = "DesertQuest", QuestLv = 1, CFrameQuest = CFrame.new(894.48, 5.14, 4392.43), CFrameMon = CFrame.new(924, 7, 4481)},
    {LvMin = 75, LvMax = 89, Mob = "Desert Officer", Quest = "DesertQuest", QuestLv = 2, CFrameQuest = CFrame.new(894.48, 5.14, 4392.43), CFrameMon = CFrame.new(1608, 10, 4371)},
    {LvMin = 90, LvMax = 99, Mob = "Snow Bandit", Quest = "SnowQuest", QuestLv = 1, CFrameQuest = CFrame.new(1389.74, 88.15, -1298.9), CFrameMon = CFrame.new(1354, 87, -1393)},
    {LvMin = 100, LvMax = 119, Mob = "Snowman", Quest = "SnowQuest", QuestLv = 2, CFrameQuest = CFrame.new(1389.74, 88.15, -1298.9), CFrameMon = CFrame.new(1201, 100, -1502)},
    {LvMin = 120, LvMax = 149, Mob = "Chief Petty Officer", Quest = "MarineQuest2", QuestLv = 1, CFrameQuest = CFrame.new(-5039.58, 27.35, 4324.68), CFrameMon = CFrame.new(-4882, 23, 4255)},
    {LvMin = 150, LvMax = 174, Mob = "Sky Bandit", Quest = "SkyQuest", QuestLv = 1, CFrameQuest = CFrame.new(-4841.83, 717.99, -2623.96), CFrameMon = CFrame.new(-4953, 296, -2899)},
    {LvMin = 175, LvMax = 189, Mob = "Dark Master", Quest = "SkyQuest", QuestLv = 2, CFrameQuest = CFrame.new(-4841.83, 717.99, -2623.96), CFrameMon = CFrame.new(-5259, 389, -2229)},
    {LvMin = 190, LvMax = 209, Mob = "Prisoner", Quest = "PrisonerQuest", QuestLv = 1, CFrameQuest = CFrame.new(5308.93, 1.66, 475.12), CFrameMon = CFrame.new(5098, 2, 468)},
    {LvMin = 210, LvMax = 249, Mob = "Dangerous Prisoner", Quest = "PrisonerQuest", QuestLv = 2, CFrameQuest = CFrame.new(5308.93, 1.66, 475.12), CFrameMon = CFrame.new(5654, 15, 866)},
    {LvMin = 250, LvMax = 274, Mob = "Toga Warrior", Quest = "ColosseumQuest", QuestLv = 1, CFrameQuest = CFrame.new(-1580.04, 6.35, -2986.47), CFrameMon = CFrame.new(-1770, 7, -2974)},
    {LvMin = 275, LvMax = 299, Mob = "Gladiator", Quest = "ColosseumQuest", QuestLv = 2, CFrameQuest = CFrame.new(-1580.04, 6.35, -2986.47), CFrameMon = CFrame.new(-1354, 7, -3164)},
    {LvMin = 300, LvMax = 324, Mob = "Military Soldier", Quest = "MagmaQuest", QuestLv = 1, CFrameQuest = CFrame.new(-5313.37, 10.95, 8515.29), CFrameMon = CFrame.new(-5363, 41, 8556)},
    {LvMin = 325, LvMax = 374, Mob = "Military Spy", Quest = "MagmaQuest", QuestLv = 2, CFrameQuest = CFrame.new(-5313.37, 10.95, 8515.29), CFrameMon = CFrame.new(-5815, 84, 8820)},
    {LvMin = 375, LvMax = 399, Mob = "Fishman Warrior", Quest = "FishmanQuest", QuestLv = 1, CFrameQuest = CFrame.new(61122.65, 18.50, 1569.3), CFrameMon = CFrame.new(60946, 37, 1369)},
    {LvMin = 400, LvMax = 449, Mob = "Fishman Commando", Quest = "FishmanQuest", QuestLv = 2, CFrameQuest = CFrame.new(61122.65, 18.50, 1569.3), CFrameMon = CFrame.new(61922, 27, 1784)},
    {LvMin = 450, LvMax = 474, Mob = "God's Guard", Quest = "SkyExp1Quest", QuestLv = 1, CFrameQuest = CFrame.new(-4721.88, 843.87, -1949.96), CFrameMon = CFrame.new(-4628, 845, -1921)},
    {LvMin = 475, LvMax = 524, Mob = "Shanda", Quest = "SkyExp1Quest", QuestLv = 2, CFrameQuest = CFrame.new(-7863.63, 5545.49, -381.48), CFrameMon = CFrame.new(-7685, 5567, -446)},
    {LvMin = 525, LvMax = 549, Mob = "Royal Squad", Quest = "SkyExp2Quest", QuestLv = 1, CFrameQuest = CFrame.new(-7903.39, 5635.98, -1410.92), CFrameMon = CFrame.new(-7654, 5637, -1407)},
    {LvMin = 550, LvMax = 624, Mob = "Royal Soldier", Quest = "SkyExp2Quest", QuestLv = 2, CFrameQuest = CFrame.new(-7903.39, 5635.98, -1410.92), CFrameMon = CFrame.new(-7836, 5636, -1676)},
    {LvMin = 625, LvMax = 649, Mob = "Galley Pirate", Quest = "FountainQuest", QuestLv = 1, CFrameQuest = CFrame.new(5259.81, 37.72, 4050.45), CFrameMon = CFrame.new(5551, 42, 3946)},
    {LvMin = 650, LvMax = 699, Mob = "Galley Captain", Quest = "FountainQuest", QuestLv = 2, CFrameQuest = CFrame.new(5259.81, 37.72, 4050.45), CFrameMon = CFrame.new(5441, 43, 4657)},
}

-- Função para obter quest atual
function GetCurrentQuest()
    local Level = Player.Data.Level.Value
    for _, v in pairs(QuestData) do
        if Level >= v.LvMin and Level <= v.LvMax then
            return v
        end
    end
    return nil
end

-- ═══════════════════════════════════════════════════════
-- FUNÇÕES DE COMBATE
-- ═══════════════════════════════════════════════════════

-- Equipar Arma
function EquipWeapon()
    pcall(function()
        for _, v in pairs(Player.Backpack:GetChildren()) do
            if v:IsA("Tool") then
                if v.ToolTip == "Melee" or v.ToolTip == "Sword" or v.ToolTip == "Blox Fruit" then
                    Player.Character.Humanoid:EquipTool(v)
                    return
                end
            end
        end
    end)
end

-- Ativar Haki
function ActivateHaki()
    if not getgenv().Settings.Combat.AutoHaki then return end
    pcall(function()
        if not Player.Character:FindFirstChild("HasBuso") then
            RemoteFunction:InvokeServer("Buso")
        end
    end)
end

-- Fast Attack
local AttackCD = tick()
function PerformAttack()
    pcall(function()
        if tick() - AttackCD < 0.1 then return end
        AttackCD = tick()
        
        local AC = game:GetService("Players").LocalPlayer.Character:FindFirstChildOfClass("Tool")
        if AC and AC:FindFirstChild("Handle") then
            game:GetService("VirtualUser"):CaptureController()
            game:GetService("VirtualUser"):Button1Down(Vector2.new(1280, 672))
            
            -- Click no mob
            for _, v in pairs(game.Workspace.Enemies:GetChildren()) do
                if v:FindFirstChild("HumanoidRootPart") and v:FindFirstChild("Humanoid") then
                    if v.Humanoid.Health > 0 then
                        local distance = (v.HumanoidRootPart.Position - Player.Character.HumanoidRootPart.Position).Magnitude
                        if distance < 100 then
                            game:GetService("VirtualUser"):CaptureController()
                            game:GetService("VirtualUser"):Button1Down(Vector2.new(1280, 672))
                        end
                    end
                end
            end
        end
    end)
end

-- ═══════════════════════════════════════════════════════
-- BRING MOBS
-- ═══════════════════════════════════════════════════════

function BringMobs(mobName, mobPos)
    if not getgenv().Settings.Misc.BringMob then return end
    
    pcall(function()
        for _, v in pairs(game.Workspace.Enemies:GetChildren()) do
            if v.Name == mobName and v:FindFirstChild("HumanoidRootPart") and v:FindFirstChild("Humanoid") then
                if v.Humanoid.Health > 0 then
                    local distance = (v.HumanoidRootPart.Position - mobPos).Magnitude
                    if distance < 350 then
                        v.HumanoidRootPart.Size = Vector3.new(60, 60, 60)
                        v.HumanoidRootPart.Transparency = 1
                        v.HumanoidRootPart.CanCollide = false
                        v.Humanoid.WalkSpeed = 0
                        v.Humanoid.JumpPower = 0
                        v.HumanoidRootPart.CFrame = mobPos
                        
                        if v.Humanoid:FindFirstChild("Animator") then
                            v.Humanoid.Animator:Destroy()
                        end
                        
                        sethiddenproperty(game.Players.LocalPlayer, "SimulationRadius", math.huge)
                    end
                end
            end
        end
    end)
end

-- ═══════════════════════════════════════════════════════
-- NO CLIP
-- ═══════════════════════════════════════════════════════

RunService.Stepped:Connect(function()
    if getgenv().Settings.Misc.NoClip then
        pcall(function()
            for _, v in pairs(Player.Character:GetDescendants()) do
                if v:IsA("BasePart") then
                    v.CanCollide = false
                end
            end
        end)
    end
end)

-- ═══════════════════════════════════════════════════════
-- SISTEMA DE AUTO FARM
-- ═══════════════════════════════════════════════════════

spawn(function()
    while wait() do
        if getgenv().Settings.Farm.Enabled then
            pcall(function()
                local QuestInfo = GetCurrentQuest()
                
                if not QuestInfo then
                    wait(3)
                    return
                end
                
                local MyLevel = Player.Data.Level.Value
                local Character = Player.Character
                
                if not Character or not Character:FindFirstChild("HumanoidRootPart") or not Character:FindFirstChild("Humanoid") then
                    wait(1)
                    return
                end
                
                local HRP = Character.HumanoidRootPart
                
                -- Equipar arma
                EquipWeapon()
                
                -- Ativar Haki
                ActivateHaki()
                
                -- Verificar quest ativa
                if not Player.PlayerGui.Main.Quest.Visible or Player.PlayerGui.Main.Quest.Container.QuestTitle.Title.Text ~= QuestInfo.Quest then
                    -- Ir para NPC da quest
                    getgenv().Settings.Misc.NoClip = true
                    
                    repeat wait()
                        HRP.CFrame = QuestInfo.CFrameQuest
                    until (HRP.Position - QuestInfo.CFrameQuest.Position).Magnitude < 5 or not getgenv().Settings.Farm.Enabled
                    
                    wait(0.5)
                    
                    -- Pegar quest
                    RemoteFunction:InvokeServer("StartQuest", QuestInfo.Quest, QuestInfo.QuestLv)
                    wait(0.5)
                    
                    getgenv().Settings.Misc.NoClip = false
                else
                    -- Farmar mobs
                    local mobFound = false
                    
                    for _, v in pairs(game.Workspace.Enemies:GetChildren()) do
                        if v.Name == QuestInfo.Mob and v:FindFirstChild("HumanoidRootPart") and v:FindFirstChild("Humanoid") then
                            if v.Humanoid.Health > 0 then
                                mobFound = true
                                
                                getgenv().Settings.Misc.NoClip = true
                                
                                repeat wait()
                                    -- Posição de ataque
                                    local attackPos = v.HumanoidRootPart.CFrame * CFrame.new(0, getgenv().Settings.Combat.Distance, 0)
                                    HRP.CFrame = attackPos
                                    
                                    -- Equipar arma
                                    EquipWeapon()
                                    
                                    -- Ativar Haki
                                    ActivateHaki()
                                    
                                    -- Bring mobs
                                    BringMobs(QuestInfo.Mob, HRP.CFrame.Position)
                                    
                                    -- Atacar
                                    if getgenv().Settings.Combat.FastAttack then
                                        PerformAttack()
                                    end
                                    
                                until not v.Parent or v.Humanoid.Health <= 0 or not getgenv().Settings.Farm.Enabled or not Player.PlayerGui.Main.Quest.Visible
                                
                                getgenv().Settings.Misc.NoClip = false
                            end
                        end
                    end
                    
                    -- Se não encontrou mob, vai para spawn
                    if not mobFound then
                        getgenv().Settings.Misc.NoClip = true
                        HRP.CFrame = QuestInfo.CFrameMon
                        wait(2)
                        getgenv().Settings.Misc.NoClip = false
                    end
                end
            end)
        end
    end
end)

-- ═══════════════════════════════════════════════════════
-- INTERFACE GRÁFICA
-- ═══════════════════════════════════════════════════════

local Library = {}

-- Screen GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "BloxUltraFarm"
ScreenGui.Parent = game:GetService("CoreGui")
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.ResetOnSpawn = false

-- Main Frame
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
MainFrame.BorderSizePixel = 0
MainFrame.Position = UDim2.new(0.02, 0, 0.25, 0)
MainFrame.Size = UDim2.new(0, 350, 0, 450)
MainFrame.Active = true
MainFrame.Draggable = true

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(0, 12)
UICorner.Parent = MainFrame

-- Header
local Header = Instance.new("Frame")
Header.Name = "Header"
Header.Parent = MainFrame
Header.BackgroundColor3 = Color3.fromRGB(255, 165, 0)
Header.BorderSizePixel = 0
Header.Size = UDim2.new(1, 0, 0, 50)

local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 12)
HeaderCorner.Parent = Header

local Title = Instance.new("TextLabel")
Title.Parent = Header
Title.BackgroundTransparency = 1
Title.Position = UDim2.new(0, 15, 0, 0)
Title.Size = UDim2.new(1, -30, 1, 0)
Title.Font = Enum.Font.GothamBold
Title.Text = "🍎 BLOX FRUITS ULTRA FARM V4"
Title.TextColor3 = Color3.fromRGB(0, 0, 0)
Title.TextSize = 16
Title.TextXAlignment = Enum.TextXAlignment.Left

-- Info Panel
local InfoPanel = Instance.new("Frame")
InfoPanel.Parent = MainFrame
InfoPanel.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
InfoPanel.BorderSizePixel = 0
InfoPanel.Position = UDim2.new(0, 10, 0, 60)
InfoPanel.Size = UDim2.new(1, -20, 0, 65)

local InfoCorner = Instance.new("UICorner")
InfoCorner.CornerRadius = UDim.new(0, 8)
InfoCorner.Parent = InfoPanel

local InfoText = Instance.new("TextLabel")
InfoText.Parent = InfoPanel
InfoText.BackgroundTransparency = 1
InfoText.Position = UDim2.new(0, 10, 0, 5)
InfoText.Size = UDim2.new(1, -20, 1, -10)
InfoText.Font = Enum.Font.Gotham
InfoText.Text = "⚡ Level: Loading...\n💰 Beli: Loading...\n🎯 Status: Aguardando..."
InfoText.TextColor3 = Color3.fromRGB(255, 255, 255)
InfoText.TextSize = 13
InfoText.TextXAlignment = Enum.TextXAlignment.Left
InfoText.TextYAlignment = Enum.TextYAlignment.Top

-- Atualizar Info
spawn(function()
    while wait(1) do
        pcall(function()
            local quest = GetCurrentQuest()
            local status = "Aguardando..."
            if getgenv().Settings.Farm.Enabled then
                status = quest and "Farmando " .. quest.Mob or "Nível não suportado"
            end
            InfoText.Text = string.format("⚡ Level: %d\n💰 Beli: %s\n🎯 Status: %s", 
                Player.Data.Level.Value,
                tostring(Player.Data.Beli.Value),
                status
            )
        end)
    end
end)

-- Função para criar Toggle
function Library:CreateToggle(name, position, callback)
    local ToggleFrame = Instance.new("Frame")
    ToggleFrame.Parent = MainFrame
    ToggleFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
    ToggleFrame.BorderSizePixel = 0
    ToggleFrame.Position = position
    ToggleFrame.Size = UDim2.new(1, -20, 0, 45)
    
    local ToggleCorner = Instance.new("UICorner")
    ToggleCorner.CornerRadius = UDim.new(0, 8)
    ToggleCorner.Parent = ToggleFrame
    
    local Label = Instance.new("TextLabel")
    Label.Parent = ToggleFrame
    Label.BackgroundTransparency = 1
    Label.Position = UDim2.new(0, 15, 0, 0)
    Label.Size = UDim2.new(0.7, 0, 1, 0)
    Label.Font = Enum.Font.GothamSemibold
    Label.Text = name
    Label.TextColor3 = Color3.fromRGB(255, 255, 255)
    Label.TextSize = 13
    Label.TextXAlignment = Enum.TextXAlignment.Left
    
    local Button = Instance.new("TextButton")
    Button.Parent = ToggleFrame
    Button.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
    Button.Position = UDim2.new(1, -65, 0.5, -15)
    Button.Size = UDim2.new(0, 55, 0, 30)
    Button.Font = Enum.Font.GothamBold
    Button.Text = "OFF"
    Button.TextColor3 = Color3.fromRGB(255, 255, 255)
    Button.TextSize = 12
    
    local ButtonCorner = Instance.new("UICorner")
    ButtonCorner.CornerRadius = UDim.new(0, 6)
    ButtonCorner.Parent = Button
    
    local toggled = false
    Button.MouseButton1Click:Connect(function()
        toggled = not toggled
        if toggled then
            Button.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
            Button.Text = "ON"
        else
            Button.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
            Button.Text = "OFF"
        end
        callback(toggled)
    end)
end

-- Criar Toggles
Library:CreateToggle("🎯 Auto Farm", UDim2.new(0, 10, 0, 135), function(v)
    getgenv().Settings.Farm.Enabled = v
end)

Library:CreateToggle("⚔️ Fast Attack", UDim2.new(0, 10, 0, 190), function(v)
    getgenv().Settings.Combat.FastAttack = v
end)

Library:CreateToggle("🧲 Bring Mobs", UDim2.new(0, 10, 0, 245), function(v)
    getgenv().Settings.Misc.BringMob = v
end)

Library:CreateToggle("🛡️ Auto Haki", UDim2.new(0, 10, 0, 300), function(v)
    getgenv().Settings.Combat.AutoHaki = v
end)

-- Footer
local Footer = Instance.new("TextLabel")
Footer.Parent = MainFrame
Footer.BackgroundTransparency = 1
Footer.Position = UDim2.new(0, 0, 1, -30)
Footer.Size = UDim2.new(1, 0, 0, 25)
Footer.Font = Enum.Font.Gotham
Footer.Text = "💎 Ultra Farm V4.0 - ez"
Footer.TextColor3 = Color3.fromRGB(120, 120, 120)
Footer.TextSize = 11

-- Notificação
game:GetService("StarterGui"):SetCore("SendNotification", {
    Title = "🍎 Blox Fruits Ultra Farm";
    Text = "✅ V4.0 Carregado! Ative Auto Farm para começar";
    Duration = 5;
})

print("═══════════════════════════════════════════════════════")
print("🍎 BLOX FRUITS ULTRA FARM V4.0")
print("✅ Script carregado com sucesso!")
print("📖 Instruções:")
print("   1. Ative 'Auto Farm'")
print("   2. Ative 'Fast Attack' para atacar mais rápido")
print("   3. Ative 'Bring Mobs' para juntar inimigos")
print("   4. Deixe farmando!")
print("═══════════════════════════════════════════════════════")
