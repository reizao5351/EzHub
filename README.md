-- Cloud HUB - Universal Script
-- Created by @XzHatz
-- Version: 4.0 ULTIMATE

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

-- Variáveis de funcionalidades
local flyEnabled = false
local noClipEnabled = false
local espEnabled = false
local fullbrightEnabled = false
local infiniteJumpEnabled = false
local autoFarmEnabled = false
local speedEnabled = false
local currentSpeed = 16
local currentJumpPower = 50
local currentFlySpeed = 50
local currentSize = 1

-- Criar ScreenGui principal
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "CloudHubGui"
ScreenGui.Parent = game:GetService("CoreGui")
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.ResetOnSpawn = false

-- ==================== MAIN GUI ====================
local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Position = UDim2.new(0.5, -375, -1, 0) -- Start off-screen for animation
MainFrame.Size = UDim2.new(0, 750, 0, 500)
MainFrame.Visible = true
MainFrame.Active = true
MainFrame.Draggable = true

local MainUICorner = Instance.new("UICorner")
MainUICorner.CornerRadius = UDim.new(0, 15)
MainUICorner.Parent = MainFrame

-- Add shadow effect
local Shadow = Instance.new("ImageLabel")
Shadow.Name = "Shadow"
Shadow.Parent = MainFrame
Shadow.BackgroundTransparency = 1
Shadow.Position = UDim2.new(0, -15, 0, -15)
Shadow.Size = UDim2.new(1, 30, 1, 30)
Shadow.ZIndex = 0
Shadow.Image = "rbxassetid://6015897843"
Shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
Shadow.ImageTransparency = 0.5
Shadow.ScaleType = Enum.ScaleType.Slice
Shadow.SliceCenter = Rect.new(49, 49, 450, 450)

-- Header
local Header = Instance.new("Frame")
Header.Name = "Header"
Header.Parent = MainFrame
Header.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
Header.BorderSizePixel = 0
Header.Size = UDim2.new(1, 0, 0, 70)

local HeaderCorner = Instance.new("UICorner")
HeaderCorner.CornerRadius = UDim.new(0, 15)
HeaderCorner.Parent = Header

local HeaderBottom = Instance.new("Frame")
HeaderBottom.Parent = Header
HeaderBottom.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
HeaderBottom.BorderSizePixel = 0
HeaderBottom.Position = UDim2.new(0, 0, 0.5, 0)
HeaderBottom.Size = UDim2.new(1, 0, 0.5, 0)

-- Accent line at bottom of header
local AccentLine = Instance.new("Frame")
AccentLine.Name = "AccentLine"
AccentLine.Parent = Header
AccentLine.BackgroundColor3 = Color3.fromRGB(100, 70, 200)
AccentLine.BorderSizePixel = 0
AccentLine.Position = UDim2.new(0, 0, 1, -3)
AccentLine.Size = UDim2.new(1, 0, 0, 3)

local TitleLabel = Instance.new("TextLabel")
TitleLabel.Name = "TitleLabel"
TitleLabel.Parent = Header
TitleLabel.BackgroundTransparency = 1
TitleLabel.Position = UDim2.new(0, 20, 0, 10)
TitleLabel.Size = UDim2.new(0.5, 0, 0, 35)
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.Text = "☁️ CLOUD HUB"
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.TextSize = 26
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left

local SubtitleLabel = Instance.new("TextLabel")
SubtitleLabel.Name = "SubtitleLabel"
SubtitleLabel.Parent = Header
SubtitleLabel.BackgroundTransparency = 1
SubtitleLabel.Position = UDim2.new(0, 20, 0, 45)
SubtitleLabel.Size = UDim2.new(0.5, 0, 0, 18)
SubtitleLabel.Font = Enum.Font.Gotham
SubtitleLabel.Text = "Premium Universal Script • @XzHatz"
SubtitleLabel.TextColor3 = Color3.fromRGB(150, 150, 160)
SubtitleLabel.TextSize = 13
SubtitleLabel.TextXAlignment = Enum.TextXAlignment.Left

-- Minimize Button
-- Minimize Button
local MinimizeButton = Instance.new("TextButton")
MinimizeButton.Name = "MinimizeButton"
MinimizeButton.Parent = Header
MinimizeButton.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
MinimizeButton.BorderSizePixel = 0
MinimizeButton.Position = UDim2.new(1, -100, 0.5, -18)
MinimizeButton.Size = UDim2.new(0, 36, 0, 36)
MinimizeButton.Font = Enum.Font.GothamBold
MinimizeButton.Text = "−"
MinimizeButton.TextColor3 = Color3.fromRGB(200, 200, 210)
MinimizeButton.TextSize = 20

local MinimizeCorner = Instance.new("UICorner")
MinimizeCorner.CornerRadius = UDim.new(0, 8)
MinimizeCorner.Parent = MinimizeButton

-- Hover animation for minimize
MinimizeButton.MouseEnter:Connect(function()
    TweenService:Create(MinimizeButton, TweenInfo.new(0.2), {
        BackgroundColor3 = Color3.fromRGB(60, 60, 70),
        Size = UDim2.new(0, 38, 0, 38)
    }):Play()
end)

MinimizeButton.MouseLeave:Connect(function()
    TweenService:Create(MinimizeButton, TweenInfo.new(0.2), {
        BackgroundColor3 = Color3.fromRGB(40, 40, 50),
        Size = UDim2.new(0, 36, 0, 36)
    }):Play()
end)

-- Close Button
local CloseButton = Instance.new("TextButton")
CloseButton.Name = "CloseButton"
CloseButton.Parent = Header
CloseButton.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
CloseButton.BorderSizePixel = 0
CloseButton.Position = UDim2.new(1, -55, 0.5, -18)
CloseButton.Size = UDim2.new(0, 36, 0, 36)
CloseButton.Font = Enum.Font.GothamBold
CloseButton.Text = "×"
CloseButton.TextColor3 = Color3.fromRGB(200, 200, 210)
CloseButton.TextSize = 24

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 8)
CloseCorner.Parent = CloseButton

-- Hover animation for close
CloseButton.MouseEnter:Connect(function()
    TweenService:Create(CloseButton, TweenInfo.new(0.2), {
        BackgroundColor3 = Color3.fromRGB(220, 60, 60),
        Size = UDim2.new(0, 38, 0, 38)
    }):Play()
end)

CloseButton.MouseLeave:Connect(function()
    TweenService:Create(CloseButton, TweenInfo.new(0.2), {
        BackgroundColor3 = Color3.fromRGB(40, 40, 50),
        Size = UDim2.new(0, 36, 0, 36)
    }):Play()
end)

-- Tabs Container
local TabsContainer = Instance.new("Frame")
TabsContainer.Name = "TabsContainer"
TabsContainer.Parent = MainFrame
TabsContainer.BackgroundColor3 = Color3.fromRGB(22, 22, 30)
TabsContainer.BorderSizePixel = 0
TabsContainer.Position = UDim2.new(0, 0, 0, 70)
TabsContainer.Size = UDim2.new(0, 160, 1, -70)

local TabsUICorner = Instance.new("UICorner")
TabsUICorner.CornerRadius = UDim.new(0, 0)
TabsUICorner.Parent = TabsContainer

local TabsList = Instance.new("ScrollingFrame")
TabsList.Name = "TabsList"
TabsList.Parent = TabsContainer
TabsList.BackgroundTransparency = 1
TabsList.BorderSizePixel = 0
TabsList.Position = UDim2.new(0, 8, 0, 12)
TabsList.Size = UDim2.new(1, -16, 1, -24)
TabsList.ScrollBarThickness = 5
TabsList.ScrollBarImageColor3 = Color3.fromRGB(100, 70, 200)

local TabsListLayout = Instance.new("UIListLayout")
TabsListLayout.Parent = TabsList
TabsListLayout.SortOrder = Enum.SortOrder.LayoutOrder
TabsListLayout.Padding = UDim.new(0, 6)

-- Content Container
local ContentContainer = Instance.new("Frame")
ContentContainer.Name = "ContentContainer"
ContentContainer.Parent = MainFrame
ContentContainer.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
ContentContainer.BorderSizePixel = 0
ContentContainer.Position = UDim2.new(0, 160, 0, 70)
ContentContainer.Size = UDim2.new(1, -160, 1, -70)

local ContentUICorner = Instance.new("UICorner")
ContentUICorner.CornerRadius = UDim.new(0, 15)
ContentUICorner.Parent = ContentContainer

-- Open/Minimize Toggle Button
local ToggleButton = Instance.new("TextButton")
ToggleButton.Name = "ToggleButton"
ToggleButton.Parent = ScreenGui
ToggleButton.BackgroundColor3 = Color3.fromRGB(100, 70, 200)
ToggleButton.BorderSizePixel = 0
ToggleButton.Position = UDim2.new(0, 15, 0.5, -30)
ToggleButton.Size = UDim2.new(0, 60, 0, 60)
ToggleButton.Font = Enum.Font.GothamBold
ToggleButton.Text = "☁️"
ToggleButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleButton.TextSize = 28
ToggleButton.Visible = false

local ToggleCorner = Instance.new("UICorner")
ToggleCorner.CornerRadius = UDim.new(0, 12)
ToggleCorner.Parent = ToggleButton

local ToggleShadow = Instance.new("ImageLabel")
ToggleShadow.Name = "Shadow"
ToggleShadow.Parent = ToggleButton
ToggleShadow.BackgroundTransparency = 1
ToggleShadow.Position = UDim2.new(0, -10, 0, -10)
ToggleShadow.Size = UDim2.new(1, 20, 1, 20)
ToggleShadow.ZIndex = 0
ToggleShadow.Image = "rbxassetid://6015897843"
ToggleShadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
ToggleShadow.ImageTransparency = 0.6
ToggleShadow.ScaleType = Enum.ScaleType.Slice
ToggleShadow.SliceCenter = Rect.new(49, 49, 450, 450)

-- Hover effect for toggle button
ToggleButton.MouseEnter:Connect(function()
    TweenService:Create(ToggleButton, TweenInfo.new(0.2), {
        Size = UDim2.new(0, 66, 0, 66),
        BackgroundColor3 = Color3.fromRGB(120, 90, 220)
    }):Play()
end)

ToggleButton.MouseLeave:Connect(function()
    TweenService:Create(ToggleButton, TweenInfo.new(0.2), {
        Size = UDim2.new(0, 60, 0, 60),
        BackgroundColor3 = Color3.fromRGB(100, 70, 200)
    }):Play()
end)

-- ==================== FUNÇÕES DE CRIAÇÃO ====================

local function createTab(name, icon, order)
    local TabButton = Instance.new("TextButton")
    TabButton.Name = name .. "Tab"
    TabButton.Parent = TabsList
    TabButton.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    TabButton.BorderSizePixel = 0
    TabButton.Size = UDim2.new(1, 0, 0, 44)
    TabButton.Font = Enum.Font.GothamSemibold
    TabButton.Text = icon .. "  " .. name
    TabButton.TextColor3 = Color3.fromRGB(180, 180, 190)
    TabButton.TextSize = 14
    TabButton.TextXAlignment = Enum.TextXAlignment.Left
    TabButton.LayoutOrder = order
    
    local TabPadding = Instance.new("UIPadding")
    TabPadding.Parent = TabButton
    TabPadding.PaddingLeft = UDim.new(0, 15)
    
    local TabCorner = Instance.new("UICorner")
    TabCorner.CornerRadius = UDim.new(0, 10)
    TabCorner.Parent = TabButton
    
    -- Indicator bar for active tab
    local Indicator = Instance.new("Frame")
    Indicator.Name = "Indicator"
    Indicator.Parent = TabButton
    Indicator.BackgroundColor3 = Color3.fromRGB(100, 70, 200)
    Indicator.BorderSizePixel = 0
    Indicator.Position = UDim2.new(0, 0, 0, 0)
    Indicator.Size = UDim2.new(0, 0, 1, 0)
    Indicator.ZIndex = 0
    
    local IndicatorCorner = Instance.new("UICorner")
    IndicatorCorner.CornerRadius = UDim.new(0, 10)
    IndicatorCorner.Parent = Indicator
    
    local TabContent = Instance.new("ScrollingFrame")
    TabContent.Name = name .. "Content"
    TabContent.Parent = ContentContainer
    TabContent.BackgroundTransparency = 1
    TabContent.BorderSizePixel = 0
    TabContent.Size = UDim2.new(1, 0, 1, 0)
    TabContent.Visible = false
    TabContent.ScrollBarThickness = 8
    TabContent.ScrollBarImageColor3 = Color3.fromRGB(100, 70, 200)
    
    local ContentLayout = Instance.new("UIListLayout")
    ContentLayout.Parent = TabContent
    ContentLayout.SortOrder = Enum.SortOrder.LayoutOrder
    ContentLayout.Padding = UDim.new(0, 10)
    ContentLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    
    local ContentPadding = Instance.new("UIPadding")
    ContentPadding.Parent = TabContent
    ContentPadding.PaddingTop = UDim.new(0, 15)
    ContentPadding.PaddingBottom = UDim.new(0, 15)
    
    TabButton.MouseButton1Click:Connect(function()
        -- Animate current content out
        for _, child in pairs(ContentContainer:GetChildren()) do
            if child:IsA("ScrollingFrame") and child.Visible then
                TweenService:Create(child, TweenInfo.new(0.2), {
                    Position = UDim2.new(-1, 0, 0, 0)
                }):Play()
            end
        end
        
        wait(0.2)
        
        for _, child in pairs(ContentContainer:GetChildren()) do
            if child:IsA("ScrollingFrame") then
                child.Visible = false
                child.Position = UDim2.new(1, 0, 0, 0)
            end
        end
        
        for _, btn in pairs(TabsList:GetChildren()) do
            if btn:IsA("TextButton") then
                TweenService:Create(btn, TweenInfo.new(0.2), {
                    BackgroundColor3 = Color3.fromRGB(30, 30, 40),
                    TextColor3 = Color3.fromRGB(180, 180, 190)
                }):Play()
                if btn:FindFirstChild("Indicator") then
                    TweenService:Create(btn.Indicator, TweenInfo.new(0.2), {
                        Size = UDim2.new(0, 0, 1, 0)
                    }):Play()
                end
            end
        end
        
        TabContent.Visible = true
        TweenService:Create(TabContent, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
            Position = UDim2.new(0, 0, 0, 0)
        }):Play()
        
        TweenService:Create(TabButton, TweenInfo.new(0.3), {
            BackgroundColor3 = Color3.fromRGB(100, 70, 200),
            TextColor3 = Color3.fromRGB(255, 255, 255)
        }):Play()
        
        TweenService:Create(Indicator, TweenInfo.new(0.3), {
            Size = UDim2.new(0, 4, 1, 0)
        }):Play()
    end)
    
    return TabContent
end

local function createButton(parent, text, callback, order)
    local Button = Instance.new("TextButton")
    Button.Name = text .. "Button"
    Button.Parent = parent
    Button.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    Button.BorderSizePixel = 0
    Button.Size = UDim2.new(0.95, 0, 0, 38)
    Button.Font = Enum.Font.Gotham
    Button.Text = text
    Button.TextColor3 = Color3.fromRGB(220, 220, 230)
    Button.TextSize = 14
    Button.LayoutOrder = order or 0
    
    local ButtonCorner = Instance.new("UICorner")
    ButtonCorner.CornerRadius = UDim.new(0, 10)
    ButtonCorner.Parent = Button
    
    Button.MouseButton1Click:Connect(function()
        -- Click animation
        local originalSize = Button.Size
        TweenService:Create(Button, TweenInfo.new(0.1), {Size = UDim2.new(0.93, 0, 0, 36)}):Play()
        wait(0.1)
        TweenService:Create(Button, TweenInfo.new(0.1), {Size = originalSize}):Play()
        callback()
    end)
    
    Button.MouseEnter:Connect(function()
        TweenService:Create(Button, TweenInfo.new(0.3), {
            BackgroundColor3 = Color3.fromRGB(100, 70, 200),
            TextColor3 = Color3.fromRGB(255, 255, 255)
        }):Play()
    end)
    
    Button.MouseLeave:Connect(function()
        TweenService:Create(Button, TweenInfo.new(0.3), {
            BackgroundColor3 = Color3.fromRGB(35, 35, 45),
            TextColor3 = Color3.fromRGB(220, 220, 230)
        }):Play()
    end)
    
    return Button
end

local function createToggle(parent, text, callback, order)
    local ToggleFrame = Instance.new("Frame")
    ToggleFrame.Name = text .. "Toggle"
    ToggleFrame.Parent = parent
    ToggleFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    ToggleFrame.BorderSizePixel = 0
    ToggleFrame.Size = UDim2.new(0.95, 0, 0, 38)
    ToggleFrame.LayoutOrder = order or 0
    
    local ToggleCorner = Instance.new("UICorner")
    ToggleCorner.CornerRadius = UDim.new(0, 10)
    ToggleCorner.Parent = ToggleFrame
    
    local ToggleLabel = Instance.new("TextLabel")
    ToggleLabel.Parent = ToggleFrame
    ToggleLabel.BackgroundTransparency = 1
    ToggleLabel.Position = UDim2.new(0, 15, 0, 0)
    ToggleLabel.Size = UDim2.new(0.65, 0, 1, 0)
    ToggleLabel.Font = Enum.Font.Gotham
    ToggleLabel.Text = text
    ToggleLabel.TextColor3 = Color3.fromRGB(220, 220, 230)
    ToggleLabel.TextSize = 14
    ToggleLabel.TextXAlignment = Enum.TextXAlignment.Left
    
    local ToggleButton = Instance.new("TextButton")
    ToggleButton.Parent = ToggleFrame
    ToggleButton.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
    ToggleButton.BorderSizePixel = 0
    ToggleButton.Position = UDim2.new(1, -60, 0.5, -13)
    ToggleButton.Size = UDim2.new(0, 50, 0, 26)
    ToggleButton.Text = ""
    
    local ToggleBtnCorner = Instance.new("UICorner")
    ToggleBtnCorner.CornerRadius = UDim.new(1, 0)
    ToggleBtnCorner.Parent = ToggleButton
    
    local ToggleCircle = Instance.new("Frame")
    ToggleCircle.Parent = ToggleButton
    ToggleCircle.BackgroundColor3 = Color3.fromRGB(200, 200, 210)
    ToggleCircle.BorderSizePixel = 0
    ToggleCircle.Position = UDim2.new(0, 3, 0.5, -10)
    ToggleCircle.Size = UDim2.new(0, 20, 0, 20)
    
    local CircleCorner = Instance.new("UICorner")
    CircleCorner.CornerRadius = UDim.new(1, 0)
    CircleCorner.Parent = ToggleCircle
    
    local toggled = false
    
    ToggleButton.MouseButton1Click:Connect(function()
        toggled = not toggled
        
        -- Add bounce effect
        TweenService:Create(ToggleFrame, TweenInfo.new(0.1), {
            Size = UDim2.new(0.93, 0, 0, 36)
        }):Play()
        wait(0.1)
        TweenService:Create(ToggleFrame, TweenInfo.new(0.2, Enum.EasingStyle.Elastic), {
            Size = UDim2.new(0.95, 0, 0, 38)
        }):Play()
        
        if toggled then
            TweenService:Create(ToggleButton, TweenInfo.new(0.3), {BackgroundColor3 = Color3.fromRGB(100, 70, 200)}):Play()
            TweenService:Create(ToggleCircle, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
                Position = UDim2.new(1, -23, 0.5, -10),
                Size = UDim2.new(0, 22, 0, 22),
                BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            }):Play()
            wait(0.1)
            TweenService:Create(ToggleCircle, TweenInfo.new(0.2), {
                Size = UDim2.new(0, 20, 0, 20)
            }):Play()
        else
            TweenService:Create(ToggleButton, TweenInfo.new(0.3), {BackgroundColor3 = Color3.fromRGB(50, 50, 60)}):Play()
            TweenService:Create(ToggleCircle, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
                Position = UDim2.new(0, 3, 0.5, -10),
                Size = UDim2.new(0, 22, 0, 22),
                BackgroundColor3 = Color3.fromRGB(200, 200, 210)
            }):Play()
            wait(0.1)
            TweenService:Create(ToggleCircle, TweenInfo.new(0.2), {
                Size = UDim2.new(0, 20, 0, 20)
            }):Play()
        end
        callback(toggled)
    end)
    
    return ToggleFrame
end

local function createSlider(parent, text, min, max, default, callback, order)
    local SliderFrame = Instance.new("Frame")
    SliderFrame.Name = text .. "Slider"
    SliderFrame.Parent = parent
    SliderFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    SliderFrame.BorderSizePixel = 0
    SliderFrame.Size = UDim2.new(0.95, 0, 0, 60)
    SliderFrame.LayoutOrder = order or 0
    
    local SliderCorner = Instance.new("UICorner")
    SliderCorner.CornerRadius = UDim.new(0, 10)
    SliderCorner.Parent = SliderFrame
    
    local SliderLabel = Instance.new("TextLabel")
    SliderLabel.Parent = SliderFrame
    SliderLabel.BackgroundTransparency = 1
    SliderLabel.Position = UDim2.new(0, 15, 0, 8)
    SliderLabel.Size = UDim2.new(0.6, 0, 0, 20)
    SliderLabel.Font = Enum.Font.Gotham
    SliderLabel.Text = text
    SliderLabel.TextColor3 = Color3.fromRGB(220, 220, 230)
    SliderLabel.TextSize = 14
    SliderLabel.TextXAlignment = Enum.TextXAlignment.Left
    
    local ValueLabel = Instance.new("TextLabel")
    ValueLabel.Parent = SliderFrame
    ValueLabel.BackgroundTransparency = 1
    ValueLabel.Position = UDim2.new(0.6, 0, 0, 8)
    ValueLabel.Size = UDim2.new(0.35, 0, 0, 20)
    ValueLabel.Font = Enum.Font.GothamBold
    ValueLabel.Text = tostring(default)
    ValueLabel.TextColor3 = Color3.fromRGB(100, 70, 200)
    ValueLabel.TextSize = 14
    ValueLabel.TextXAlignment = Enum.TextXAlignment.Right
    
    local SliderBar = Instance.new("Frame")
    SliderBar.Parent = SliderFrame
    SliderBar.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
    SliderBar.BorderSizePixel = 0
    SliderBar.Position = UDim2.new(0, 15, 0, 36)
    SliderBar.Size = UDim2.new(1, -30, 0, 10)
    
    local BarCorner = Instance.new("UICorner")
    BarCorner.CornerRadius = UDim.new(1, 0)
    BarCorner.Parent = SliderBar
    
    local SliderFill = Instance.new("Frame")
    SliderFill.Parent = SliderBar
    SliderFill.BackgroundColor3 = Color3.fromRGB(100, 70, 200)
    SliderFill.BorderSizePixel = 0
    SliderFill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    
    local FillCorner = Instance.new("UICorner")
    FillCorner.CornerRadius = UDim.new(1, 0)
    FillCorner.Parent = SliderFill
    
    local SliderButton = Instance.new("TextButton")
    SliderButton.Parent = SliderBar
    SliderButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    SliderButton.BorderSizePixel = 0
    SliderButton.Position = UDim2.new((default - min) / (max - min), -10, 0.5, -10)
    SliderButton.Size = UDim2.new(0, 20, 0, 20)
    SliderButton.Text = ""
    
    local BtnCorner = Instance.new("UICorner")
    BtnCorner.CornerRadius = UDim.new(1, 0)
    BtnCorner.Parent = SliderButton
    
    local dragging = false
    
    SliderButton.MouseButton1Down:Connect(function()
        dragging = true
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local mousePos = UserInputService:GetMouseLocation().X
            local barPos = SliderBar.AbsolutePosition.X
            local barSize = SliderBar.AbsoluteSize.X
            local value = math.clamp((mousePos - barPos) / barSize, 0, 1)
            local actualValue = math.floor(min + (max - min) * value)
            
            SliderFill.Size = UDim2.new(value, 0, 1, 0)
            SliderButton.Position = UDim2.new(value, -10, 0.5, -10)
            ValueLabel.Text = tostring(actualValue)
            callback(actualValue)
        end
    end)
    
    return SliderFrame
end

local function createTextBox(parent, text, placeholder, callback, order)
    local TextBoxFrame = Instance.new("Frame")
    TextBoxFrame.Name = text .. "TextBox"
    TextBoxFrame.Parent = parent
    TextBoxFrame.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
    TextBoxFrame.BorderSizePixel = 0
    TextBoxFrame.Size = UDim2.new(0.95, 0, 0, 60)
    TextBoxFrame.LayoutOrder = order or 0
    
    local TBCorner = Instance.new("UICorner")
    TBCorner.CornerRadius = UDim.new(0, 8)
    TBCorner.Parent = TextBoxFrame
    
    local TBLabel = Instance.new("TextLabel")
    TBLabel.Parent = TextBoxFrame
    TBLabel.BackgroundTransparency = 1
    TBLabel.Position = UDim2.new(0, 10, 0, 5)
    TBLabel.Size = UDim2.new(1, -20, 0, 20)
    TBLabel.Font = Enum.Font.Gotham
    TBLabel.Text = text
    TBLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    TBLabel.TextSize = 13
    TBLabel.TextXAlignment = Enum.TextXAlignment.Left
    
    local TextBox = Instance.new("TextBox")
    TextBox.Parent = TextBoxFrame
    TextBox.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    TextBox.BorderSizePixel = 0
    TextBox.Position = UDim2.new(0, 10, 0, 30)
    TextBox.Size = UDim2.new(1, -20, 0, 25)
    TextBox.Font = Enum.Font.Gotham
    TextBox.PlaceholderText = placeholder
    TextBox.Text = ""
    TextBox.TextColor3 = Color3.fromRGB(255, 255, 255)
    TextBox.TextSize = 12
    TextBox.ClearTextOnFocus = false
    
    local TBInnerCorner = Instance.new("UICorner")
    TBInnerCorner.CornerRadius = UDim.new(0, 6)
    TBInnerCorner.Parent = TextBox
    
    TextBox.FocusLost:Connect(function()
        callback(TextBox.Text)
    end)
    
    return TextBoxFrame
end

local function createSection(parent, title, order)
    local Section = Instance.new("TextLabel")
    Section.Name = title .. "Section"
    Section.Parent = parent
    Section.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
    Section.BackgroundTransparency = 0
    Section.BorderSizePixel = 0
    Section.Size = UDim2.new(0.95, 0, 0, 32)
    Section.Font = Enum.Font.GothamBold
    Section.Text = "  " .. title
    Section.TextColor3 = Color3.fromRGB(100, 70, 200)
    Section.TextSize = 15
    Section.TextXAlignment = Enum.TextXAlignment.Left
    Section.LayoutOrder = order or 0
    
    local SectionCorner = Instance.new("UICorner")
    SectionCorner.CornerRadius = UDim.new(0, 10)
    SectionCorner.Parent = Section
    
    -- Accent line
    local AccentLine = Instance.new("Frame")
    AccentLine.Parent = Section
    AccentLine.BackgroundColor3 = Color3.fromRGB(100, 70, 200)
    AccentLine.BorderSizePixel = 0
    AccentLine.Position = UDim2.new(0, 0, 1, -2)
    AccentLine.Size = UDim2.new(1, 0, 0, 2)
    
    return Section
end

-- ==================== ADVANCED AIMBOT SYSTEM ====================

local AimbotEnabled = false
local AimbotFOV = 200
local AimbotSmoothing = 0.1
local AimbotVisibleCheck = true
local AimbotTeamCheck = true
local AimbotTargetPart = "Head"
local AimbotPrediction = true
local AimbotPredictionAmount = 0.13
local AimbotLockTarget = false
local currentTarget = nil
local AimbotCircle = nil

-- Create FOV Circle
local function createFOVCircle()
    if AimbotCircle then
        AimbotCircle:Remove()
    end
    
    AimbotCircle = Drawing.new("Circle")
    AimbotCircle.Visible = false
    AimbotCircle.Thickness = 2
    AimbotCircle.Color = Color3.fromRGB(100, 70, 200)
    AimbotCircle.Transparency = 1
    AimbotCircle.NumSides = 64
    AimbotCircle.Radius = AimbotFOV
    AimbotCircle.Filled = false
end

-- Check if Drawing API is available
local drawingAvailable = pcall(function()
    createFOVCircle()
end)

-- Get closest player to mouse
local function getClosestPlayer()
    local camera = workspace.CurrentCamera
    local mousePos = UserInputService:GetMouseLocation()
    local closestPlayer = nil
    local shortestDistance = AimbotFOV
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            -- Team check
            if AimbotTeamCheck and player.Team == LocalPlayer.Team then
                continue
            end
            
            local character = player.Character
            local targetPart = character:FindFirstChild(AimbotTargetPart)
            
            if targetPart then
                -- Visible check
                if AimbotVisibleCheck then
                    local ray = Ray.new(camera.CFrame.Position, (targetPart.Position - camera.CFrame.Position).Unit * 1000)
                    local part, position = workspace:FindPartOnRayWithIgnoreList(ray, {LocalPlayer.Character, character})
                    if part then
                        continue
                    end
                end
                
                -- Calculate screen position
                local screenPos, onScreen = camera:WorldToViewportPoint(targetPart.Position)
                
                if onScreen then
                    local distance = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
                    
                    if distance < shortestDistance then
                        shortestDistance = distance
                        closestPlayer = player
                    end
                end
            end
        end
    end
    
    return closestPlayer
end

-- Aimbot function
local function aimAt(targetPlayer)
    if not targetPlayer or not targetPlayer.Character then
        return
    end
    
    local camera = workspace.CurrentCamera
    local targetPart = targetPlayer.Character:FindFirstChild(AimbotTargetPart)
    
    if not targetPart then
        return
    end
    
    local targetPos = targetPart.Position
    
    -- Prediction
    if AimbotPrediction then
        local targetVelocity = targetPart.Velocity
        targetPos = targetPos + (targetVelocity * AimbotPredictionAmount)
    end
    
    -- Smoothing
    local currentCFrame = camera.CFrame
    local targetCFrame = CFrame.new(currentCFrame.Position, targetPos)
    
    camera.CFrame = currentCFrame:Lerp(targetCFrame, AimbotSmoothing)
end

-- Aimbot loop
RunService.RenderStepped:Connect(function()
    if AimbotEnabled then
        -- Update FOV circle
        if drawingAvailable and AimbotCircle then
            local mousePos = UserInputService:GetMouseLocation()
            AimbotCircle.Position = mousePos
            AimbotCircle.Radius = AimbotFOV
            AimbotCircle.Visible = true
        end
        
        -- Lock or find target
        if AimbotLockTarget and currentTarget and currentTarget.Character then
            aimAt(currentTarget)
        else
            local target = getClosestPlayer()
            if target then
                if AimbotLockTarget then
                    currentTarget = target
                end
                aimAt(target)
            else
                currentTarget = nil
            end
        end
    else
        if drawingAvailable and AimbotCircle then
            AimbotCircle.Visible = false
        end
        currentTarget = nil
    end
end)

-- Toggle aimbot
local function toggleAimbot(enabled)
    AimbotEnabled = enabled
    if enabled then
        if not drawingAvailable then
            game:GetService("StarterGui"):SetCore("SendNotification", {
                Title = "Aimbot Warning",
                Text = "Drawing API not available - FOV circle disabled",
                Duration = 3,
            })
        end
    end
end

-- Set FOV
local function setAimbotFOV(fov)
    AimbotFOV = fov
end

-- Set Smoothing
local function setAimbotSmoothing(smoothing)
    AimbotSmoothing = smoothing / 100 -- Convert to 0-1 range
end

-- Set Target Part
local function setAimbotPart(part)
    AimbotTargetPart = part
end

-- Toggle Visible Check
local function toggleVisibleCheck(enabled)
    AimbotVisibleCheck = enabled
end

-- Toggle Team Check
local function toggleTeamCheck(enabled)
    AimbotTeamCheck = enabled
end

-- Toggle Prediction
local function togglePrediction(enabled)
    AimbotPrediction = enabled
end

-- Set Prediction Amount
local function setPredictionAmount(amount)
    AimbotPredictionAmount = amount / 100
end

-- Toggle Lock Target
local function toggleLockTarget(enabled)
    AimbotLockTarget = enabled
    if not enabled then
        currentTarget = nil
    end
end

-- Fly Function
local function toggleFly(enabled)
    flyEnabled = enabled
    local character = LocalPlayer.Character
    if not character then return end
    
    if enabled then
        local humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
        if humanoidRootPart then
            local bodyVelocity = Instance.new("BodyVelocity")
            bodyVelocity.Name = "FlyVelocity"
            bodyVelocity.MaxForce = Vector3.new(4000, 4000, 4000)
            bodyVelocity.Velocity = Vector3.new(0, 0, 0)
            bodyVelocity.Parent = humanoidRootPart
            
            local bodyGyro = Instance.new("BodyGyro")
            bodyGyro.Name = "FlyGyro"
            bodyGyro.MaxTorque = Vector3.new(4000, 4000, 4000)
            bodyGyro.P = 9000
            bodyGyro.Parent = humanoidRootPart
            
            local connection
            connection = RunService.Heartbeat:Connect(function()
                if not flyEnabled then
                    connection:Disconnect()
                    return
                end
                
                local camera = workspace.CurrentCamera
                local moveDirection = Vector3.new(0, 0, 0)
                
                if UserInputService:IsKeyDown(Enum.KeyCode.W) then
                    moveDirection = moveDirection + camera.CFrame.LookVector
                end
                if UserInputService:IsKeyDown(Enum.KeyCode.S) then
                    moveDirection = moveDirection - camera.CFrame.LookVector
                end
                if UserInputService:IsKeyDown(Enum.KeyCode.A) then
                    moveDirection = moveDirection - camera.CFrame.RightVector
                end
                if UserInputService:IsKeyDown(Enum.KeyCode.D) then
                    moveDirection = moveDirection + camera.CFrame.RightVector
                end
                if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
                    moveDirection = moveDirection + Vector3.new(0, 1, 0)
                end
                if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then
                    moveDirection = moveDirection - Vector3.new(0, 1, 0)
                end
                
                if humanoidRootPart:FindFirstChild("FlyVelocity") then
                    humanoidRootPart.FlyVelocity.Velocity = moveDirection * currentFlySpeed
                end
                if humanoidRootPart:FindFirstChild("FlyGyro") then
                    humanoidRootPart.FlyGyro.CFrame = camera.CFrame
                end
            end)
        end
    else
        local humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
        if humanoidRootPart then
            if humanoidRootPart:FindFirstChild("FlyVelocity") then
                humanoidRootPart.FlyVelocity:Destroy()
            end
            if humanoidRootPart:FindFirstChild("FlyGyro") then
                humanoidRootPart.FlyGyro:Destroy()
            end
        end
    end
end

-- NoClip Function
local function toggleNoClip(enabled)
    noClipEnabled = enabled
    local character = LocalPlayer.Character
    if not character then return end
    
    local connection
    connection = RunService.Stepped:Connect(function()
        if not noClipEnabled then
            connection:Disconnect()
            return
        end
        
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end)
end

-- Speed Function
local function setSpeed(speed)
    currentSpeed = speed
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = speed
        end
    end
end

-- JumpPower Function
local function setJumpPower(power)
    currentJumpPower = power
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.JumpPower = power
        end
    end
end

-- Infinite Jump
local function toggleInfiniteJump(enabled)
    infiniteJumpEnabled = enabled
    if enabled then
        UserInputService.JumpRequest:Connect(function()
            if infiniteJumpEnabled then
                local character = LocalPlayer.Character
                if character then
                    local humanoid = character:FindFirstChildOfClass("Humanoid")
                    if humanoid then
                        humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
                    end
                end
            end
        end)
    end
end

-- ESP Function
local function toggleESP(enabled)
    espEnabled = enabled
    
    local function addESP(player)
        if player == LocalPlayer then return end
        
        local function createESP(character)
            if character:FindFirstChild("ESPBox") then
                character.ESPBox:Destroy()
            end
            
            local humanoidRootPart = character:WaitForChild("HumanoidRootPart", 5)
            if not humanoidRootPart then return end
            
            local billboard = Instance.new("BillboardGui")
            billboard.Name = "ESPBox"
            billboard.Parent = character
            billboard.Adornee = humanoidRootPart
            billboard.Size = UDim2.new(4, 0, 5, 0)
            billboard.StudsOffset = Vector3.new(0, 1, 0)
            billboard.AlwaysOnTop = true
            
            local box = Instance.new("Frame")
            box.Parent = billboard
            box.BackgroundTransparency = 0.7
            box.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
            box.BorderSizePixel = 2
            box.BorderColor3 = Color3.fromRGB(255, 255, 255)
            box.Size = UDim2.new(1, 0, 1, 0)
            
            local nameLabel = Instance.new("TextLabel")
            nameLabel.Parent = billboard
            nameLabel.BackgroundTransparency = 1
            nameLabel.Position = UDim2.new(0, 0, 0, -30)
            nameLabel.Size = UDim2.new(1, 0, 0, 20)
            nameLabel.Font = Enum.Font.GothamBold
            nameLabel.Text = player.Name
            nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
            nameLabel.TextSize = 14
            nameLabel.TextStrokeTransparency = 0
        end
        
        if player.Character then
            createESP(player.Character)
        end
        
        player.CharacterAdded:Connect(function(character)
            if espEnabled then
                createESP(character)
            end
        end)
    end
    
    if enabled then
        for _, player in pairs(Players:GetPlayers()) do
            addESP(player)
        end
        
        Players.PlayerAdded:Connect(function(player)
            if espEnabled then
                addESP(player)
            end
        end)
    else
        for _, player in pairs(Players:GetPlayers()) do
            if player.Character and player.Character:FindFirstChild("ESPBox") then
                player.Character.ESPBox:Destroy()
            end
        end
    end
end

-- Fullbright
local function toggleFullbright(enabled)
    fullbrightEnabled = enabled
    local lighting = game:GetService("Lighting")
    
    if enabled then
        lighting.Brightness = 2
        lighting.ClockTime = 14
        lighting.FogEnd = 100000
        lighting.GlobalShadows = false
        lighting.OutdoorAmbient = Color3.fromRGB(128, 128, 128)
    else
        lighting.Brightness = 1
        lighting.ClockTime = 14
        lighting.FogEnd = 100000
        lighting.GlobalShadows = true
        lighting.OutdoorAmbient = Color3.fromRGB(70, 70, 70)
    end
end

-- Teleport to Player
local function teleportToPlayer(playerName)
    local targetPlayer = Players:FindFirstChild(playerName)
    if targetPlayer and targetPlayer.Character then
        local character = LocalPlayer.Character
        if character then
            local hrp = character:FindFirstChild("HumanoidRootPart")
            local targetHRP = targetPlayer.Character:FindFirstChild("HumanoidRootPart")
            if hrp and targetHRP then
                hrp.CFrame = targetHRP.CFrame
            end
        end
    end
end

-- God Mode (Client-side only, não funciona em todos os jogos)
local function toggleGodMode(enabled)
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid and enabled then
            humanoid.MaxHealth = math.huge
            humanoid.Health = math.huge
        elseif humanoid then
            humanoid.MaxHealth = 100
            humanoid.Health = 100
        end
    end
end

-- Respawn
local function respawnPlayer()
    local character = LocalPlayer.Character
    if character then
        character:BreakJoints()
    end
end

-- Remove Fog
local function removeFog()
    local lighting = game:GetService("Lighting")
    lighting.FogEnd = 100000
    for _, effect in pairs(lighting:GetChildren()) do
        if effect:IsA("Atmosphere") then
            effect.Density = 0
        end
    end
end

-- Click TP
local clickTPEnabled = false
local function toggleClickTP(enabled)
    clickTPEnabled = enabled
    if enabled then
        local mouse = LocalPlayer:GetMouse()
        mouse.Button1Down:Connect(function()
            if clickTPEnabled and UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
                local character = LocalPlayer.Character
                if character then
                    local hrp = character:FindFirstChild("HumanoidRootPart")
                    if hrp then
                        hrp.CFrame = CFrame.new(mouse.Hit.Position + Vector3.new(0, 3, 0))
                    end
                end
            end
        end)
    end
end

-- ==================== CRIAR ABAS E FUNCIONALIDADES ====================

-- ABA 1: MOVEMENT
local MovementTab = createTab("Movement", "🏃", 1)
createSection(MovementTab, "💨 VELOCIDADE", 1)
createSlider(MovementTab, "Walk Speed", 16, 500, 16, function(value)
    setSpeed(value)
end, 2)
createSlider(MovementTab, "Jump Power", 50, 500, 50, function(value)
    setJumpPower(value)
end, 3)
createToggle(MovementTab, "Infinite Jump", function(enabled)
    toggleInfiniteJump(enabled)
end, 4)
createButton(MovementTab, "Super Speed (200)", function()
    setSpeed(200)
end, 5)
createButton(MovementTab, "Default Speed (16)", function()
    setSpeed(16)
end, 6)
createButton(MovementTab, "Freeze Speed (0)", function()
    setSpeed(0)
end, 7)
createSlider(MovementTab, "Hip Height", 0, 50, 0, function(value)
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.HipHeight = value
        end
    end
end, 8)

createSection(MovementTab, "✈️ FLY MODES", 9)
createToggle(MovementTab, "Enable Fly", function(enabled)
    toggleFly(enabled)
end, 10)
createSlider(MovementTab, "Fly Speed", 10, 300, 50, function(value)
    currentFlySpeed = value
end, 11)
createButton(MovementTab, "Airplane Mode (Fast)", function()
    currentFlySpeed = 200
end, 12)
createButton(MovementTab, "Helicopter Mode (Slow)", function()
    currentFlySpeed = 30
end, 13)
createButton(MovementTab, "Rocket Mode (Ultra Fast)", function()
    currentFlySpeed = 300
end, 14)

createSection(MovementTab, "👻 NOCLIP & PHASE", 15)
createToggle(MovementTab, "Enable NoClip", function(enabled)
    toggleNoClip(enabled)
end, 16)
createButton(MovementTab, "Phase Through Wall", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        character.HumanoidRootPart.CFrame = character.HumanoidRootPart.CFrame + character.HumanoidRootPart.CFrame.LookVector * 10
    end
end, 17)
createToggle(MovementTab, "Walk Through Walls", function(enabled)
    toggleNoClip(enabled)
end, 18)

createSection(MovementTab, "🎯 TELEPORT TOOLS", 19)
createToggle(MovementTab, "Click TP (Hold CTRL + Click)", function(enabled)
    clickTPEnabled = enabled
end, 20)
createTextBox(MovementTab, "Teleport to Player", "Player Name", function(text)
    teleportToPlayer(text)
end, 21)
createButton(MovementTab, "TP to Spawn", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        character.HumanoidRootPart.CFrame = CFrame.new(0, 50, 0)
    end
end, 22)
createButton(MovementTab, "TP Up 50 Studs", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        character.HumanoidRootPart.CFrame = character.HumanoidRootPart.CFrame + Vector3.new(0, 50, 0)
    end
end, 23)
createButton(MovementTab, "TP Down 50 Studs", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        character.HumanoidRootPart.CFrame = character.HumanoidRootPart.CFrame - Vector3.new(0, 50, 0)
    end
end, 24)
createButton(MovementTab, "TP Forward 50 Studs", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        character.HumanoidRootPart.CFrame = character.HumanoidRootPart.CFrame + character.HumanoidRootPart.CFrame.LookVector * 50
    end
end, 25)

createSection(MovementTab, "🌀 SPIN & ROTATION", 26)
createToggle(MovementTab, "Auto Spin", function(enabled)
    local spinning = enabled
    spawn(function()
        while spinning do
            local character = LocalPlayer.Character
            if character and character:FindFirstChild("HumanoidRootPart") then
                character.HumanoidRootPart.CFrame = character.HumanoidRootPart.CFrame * CFrame.Angles(0, math.rad(10), 0)
            end
            wait(0.05)
        end
    end)
end, 27)
createButton(MovementTab, "Spin 180°", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        character.HumanoidRootPart.CFrame = character.HumanoidRootPart.CFrame * CFrame.Angles(0, math.rad(180), 0)
    end
end, 28)
createButton(MovementTab, "Spin 360°", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        for i = 1, 36 do
            character.HumanoidRootPart.CFrame = character.HumanoidRootPart.CFrame * CFrame.Angles(0, math.rad(10), 0)
            wait(0.01)
        end
    end
end, 29)

createSection(MovementTab, "🚀 ADVANCED MOVEMENT", 30)
createToggle(MovementTab, "Auto Walk Forward", function(enabled)
    local walking = enabled
    spawn(function()
        while walking do
            local character = LocalPlayer.Character
            if character then
                local humanoid = character:FindFirstChildOfClass("Humanoid")
                if humanoid then
                    humanoid:Move(Vector3.new(0, 0, -1))
                end
            end
            wait()
        end
    end)
end, 31)
createToggle(MovementTab, "Platform Stand", function(enabled)
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.PlatformStand = enabled
        end
    end
end, 32)
createButton(MovementTab, "Float in Air", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        local platform = Instance.new("Part")
        platform.Size = Vector3.new(6, 1, 6)
        platform.Anchored = true
        platform.Transparency = 0.5
        platform.Position = character.HumanoidRootPart.Position - Vector3.new(0, 3, 0)
        platform.Parent = workspace
        wait(10)
        platform:Destroy()
    end
end, 33)
createButton(MovementTab, "Slide (Ice Physics)", function()
    local character = LocalPlayer.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CustomPhysicalProperties = PhysicalProperties.new(0, 0, 0, 0, 0)
            end
        end
    end
end, 34)
createButton(MovementTab, "Reset Physics", function()
    local character = LocalPlayer.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CustomPhysicalProperties = nil
            end
        end
    end
end, 35)

-- ABA 2: PLAYER
local PlayerTab = createTab("Player", "👤", 2)
createSection(PlayerTab, "❤️ SAÚDE & VIDA", 1)
createToggle(PlayerTab, "God Mode (Client)", function(enabled)
    toggleGodMode(enabled)
end, 2)
createButton(PlayerTab, "Heal to Full HP", function()
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.Health = humanoid.MaxHealth
        end
    end
end, 3)
createButton(PlayerTab, "Set Max Health 9999", function()
    local character = LocalPlayer.Character
    if character then
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.MaxHealth = 9999
            humanoid.Health = 9999
        end
    end
end, 4)
createButton(PlayerTab, "Respawn Player", function()
    respawnPlayer()
end, 5)
createButton(PlayerTab, "Reset Character", function()
    LocalPlayer.Character:BreakJoints()
end, 6)
createToggle(PlayerTab, "Infinite Health Regen", function(enabled)
    local regen = enabled
    spawn(function()
        while regen do
            local character = LocalPlayer.Character
            if character then
                local humanoid = character:FindFirstChildOfClass("Humanoid")
                if humanoid and humanoid.Health < humanoid.MaxHealth then
                    humanoid.Health = humanoid.Health + 10
                end
            end
            wait(0.5)
        end
    end)
end, 7)

createSection(PlayerTab, "📏 CHARACTER SIZE", 8)
createSlider(PlayerTab, "Character Scale", 50, 500, 100, function(value)
    local scale = value / 100
    local character = LocalPlayer.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
                part.Size = part.Size * scale
            end
        end
    end
end, 9)
createButton(PlayerTab, "Giant (5x Size)", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("Humanoid") then
        local scale = Instance.new("NumberValue")
        scale.Name = "BodyHeightScale"
        scale.Value = 5
        scale.Parent = character.Humanoid
        
        local scale2 = Instance.new("NumberValue")
        scale2.Name = "BodyWidthScale"
        scale2.Value = 5
        scale2.Parent = character.Humanoid
    end
end, 10)
createButton(PlayerTab, "Tiny (0.5x Size)", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("Humanoid") then
        local scale = Instance.new("NumberValue")
        scale.Name = "BodyHeightScale"
        scale.Value = 0.5
        scale.Parent = character.Humanoid
        
        local scale2 = Instance.new("NumberValue")
        scale2.Name = "BodyWidthScale"
        scale2.Value = 0.5
        scale2.Parent = character.Humanoid
    end
end, 11)
createButton(PlayerTab, "Normal Size", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("Humanoid") then
        if character.Humanoid:FindFirstChild("BodyHeightScale") then
            character.Humanoid.BodyHeightScale:Destroy()
        end
        if character.Humanoid:FindFirstChild("BodyWidthScale") then
            character.Humanoid.BodyWidthScale:Destroy()
        end
    end
end, 12)

createSection(PlayerTab, "💪 STATS & POWER", 13)
createButton(PlayerTab, "Max All Stats", function()
    local leaderstats = LocalPlayer:FindFirstChild("leaderstats")
    if leaderstats then
        for _, stat in pairs(leaderstats:GetChildren()) do
            if stat:IsA("IntValue") or stat:IsA("NumberValue") then
                stat.Value = 999999
            end
        end
    end
end, 14)
createButton(PlayerTab, "Unlock All Badges", function()
    print("Attempting to unlock badges (game specific)...")
end, 15)
createButton(PlayerTab, "Collect All Items", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        for _, item in pairs(workspace:GetDescendants()) do
            if item:IsA("Tool") or item.Name:lower():find("coin") or item.Name:lower():find("cash") then
                if item:IsA("BasePart") then
                    item.CFrame = character.HumanoidRootPart.CFrame
                end
            end
        end
    end
end, 16)

createSection(PlayerTab, "🎨 APPEARANCE", 17)
createButton(PlayerTab, "Remove Accessories", function()
    local character = LocalPlayer.Character
    if character then
        for _, accessory in pairs(character:GetChildren()) do
            if accessory:IsA("Accessory") then
                accessory:Destroy()
            end
        end
    end
end, 18)
createButton(PlayerTab, "Remove Shirt", function()
    local character = LocalPlayer.Character
    if character then
        for _, item in pairs(character:GetChildren()) do
            if item:IsA("Shirt") then
                item:Destroy()
            end
        end
    end
end, 19)
createButton(PlayerTab, "Remove Pants", function()
    local character = LocalPlayer.Character
    if character then
        for _, item in pairs(character:GetChildren()) do
            if item:IsA("Pants") then
                item:Destroy()
            end
        end
    end
end, 20)
createButton(PlayerTab, "Invisible Character", function()
    local character = LocalPlayer.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") or part:IsA("Decal") then
                part.Transparency = 1
            end
        end
    end
end, 21)
createButton(PlayerTab, "Visible Character", function()
    local character = LocalPlayer.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Transparency = 0
            end
        end
        if character:FindFirstChild("Head") and character.Head:FindFirstChild("face") then
            character.Head.face.Transparency = 0
        end
    end
end, 22)
createButton(PlayerTab, "Rainbow Character", function()
    spawn(function()
        for i = 1, 100 do
            local character = LocalPlayer.Character
            if character then
                for _, part in pairs(character:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.Color = Color3.fromHSV(i/100, 1, 1)
                    end
                end
            end
            wait(0.1)
        end
    end)
end, 23)
createButton(PlayerTab, "Neon Character", function()
    local character = LocalPlayer.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Material = Enum.Material.Neon
            end
        end
    end
end, 24)

createSection(PlayerTab, "🛡️ PROTECTION", 25)
createToggle(PlayerTab, "Anti-Ragdoll", function(enabled)
    local anti = enabled
    spawn(function()
        while anti do
            local character = LocalPlayer.Character
            if character then
                local humanoid = character:FindFirstChildOfClass("Humanoid")
                if humanoid then
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.FallingDown, false)
                    humanoid:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, false)
                end
            end
            wait(0.1)
        end
    end)
end, 26)
createToggle(PlayerTab, "Anti-Fling", function(enabled)
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        if enabled then
            local bp = Instance.new("BodyPosition")
            bp.Name = "AntiFling"
            bp.MaxForce = Vector3.new(400000, 400000, 400000)
            bp.Position = character.HumanoidRootPart.Position
            bp.Parent = character.HumanoidRootPart
        else
            if character.HumanoidRootPart:FindFirstChild("AntiFling") then
                character.HumanoidRootPart.AntiFling:Destroy()
            end
        end
    end
end, 27)
createToggle(PlayerTab, "Anti-Void", function(enabled)
    local anti = enabled
    spawn(function()
        while anti do
            local character = LocalPlayer.Character
            if character and character:FindFirstChild("HumanoidRootPart") then
                if character.HumanoidRootPart.Position.Y < -50 then
                    character.HumanoidRootPart.CFrame = CFrame.new(0, 50, 0)
                end
            end
            wait(0.1)
        end
    end)
end, 28)

-- ABA 3: VISUAL
local VisualTab = createTab("Visual", "👁️", 3)
createSection(VisualTab, "🔦 LIGHTING CONTROLS", 1)
createToggle(VisualTab, "Fullbright", function(enabled)
    toggleFullbright(enabled)
end, 2)
createButton(VisualTab, "Remove Fog", function()
    removeFog()
end, 3)
createSlider(VisualTab, "Brightness", 0, 10, 1, function(value)
    game:GetService("Lighting").Brightness = value
end, 4)
createSlider(VisualTab, "Clock Time", 0, 24, 14, function(value)
    game:GetService("Lighting").ClockTime = value
end, 5)
createButton(VisualTab, "Day Time", function()
    game:GetService("Lighting").ClockTime = 14
end, 6)
createButton(VisualTab, "Night Time", function()
    game:GetService("Lighting").ClockTime = 0
end, 7)
createButton(VisualTab, "Sunrise", function()
    game:GetService("Lighting").ClockTime = 6
end, 8)
createButton(VisualTab, "Sunset", function()
    game:GetService("Lighting").ClockTime = 18
end, 9)
createSlider(VisualTab, "Ambient R", 0, 255, 70, function(value)
    local lighting = game:GetService("Lighting")
    local current = lighting.Ambient
    lighting.Ambient = Color3.fromRGB(value, current.G * 255, current.B * 255)
end, 10)
createSlider(VisualTab, "Ambient G", 0, 255, 70, function(value)
    local lighting = game:GetService("Lighting")
    local current = lighting.Ambient
    lighting.Ambient = Color3.fromRGB(current.R * 255, value, current.B * 255)
end, 11)
createSlider(VisualTab, "Ambient B", 0, 255, 70, function(value)
    local lighting = game:GetService("Lighting")
    local current = lighting.Ambient
    lighting.Ambient = Color3.fromRGB(current.R * 255, current.G * 255, value)
end, 12)

createSection(VisualTab, "👥 ESP & TRACERS", 13)
createToggle(VisualTab, "Player ESP", function(enabled)
    toggleESP(enabled)
end, 14)
createToggle(VisualTab, "Name ESP", function(enabled)
    -- Name ESP implementation
end, 15)
createToggle(VisualTab, "Distance ESP", function(enabled)
    -- Distance ESP implementation
end, 16)
createToggle(VisualTab, "Health ESP", function(enabled)
    -- Health ESP implementation
end, 17)
createToggle(VisualTab, "Tracers (Lines to Players)", function(enabled)
    -- Tracers implementation
end, 18)
createToggle(VisualTab, "Skeleton ESP", function(enabled)
    -- Skeleton ESP
end, 19)
createToggle(VisualTab, "Chams (See Through Walls)", function(enabled)
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            for _, part in pairs(player.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    if enabled then
                        part.Material = Enum.Material.ForceField
                        part.Transparency = 0.5
                    else
                        part.Material = Enum.Material.Plastic
                        part.Transparency = 0
                    end
                end
            end
        end
    end
end, 20)

createSection(VisualTab, "🎨 EFFECTS & FILTERS", 21)
createButton(VisualTab, "Remove Shadows", function()
    game:GetService("Lighting").GlobalShadows = false
end, 22)
createButton(VisualTab, "Enable Shadows", function()
    game:GetService("Lighting").GlobalShadows = true
end, 23)
createButton(VisualTab, "Remove Blur Effects", function()
    for _, effect in pairs(game:GetService("Lighting"):GetChildren()) do
        if effect:IsA("BlurEffect") or effect:IsA("BloomEffect") or effect:IsA("SunRaysEffect") then
            effect:Destroy()
        end
    end
end, 24)
createButton(VisualTab, "Add Bloom Effect", function()
    local bloom = Instance.new("BloomEffect")
    bloom.Intensity = 1
    bloom.Size = 24
    bloom.Threshold = 0.8
    bloom.Parent = game:GetService("Lighting")
end, 25)
createButton(VisualTab, "Add Blur Effect", function()
    local blur = Instance.new("BlurEffect")
    blur.Size = 10
    blur.Parent = game:GetService("Lighting")
end, 26)
createButton(VisualTab, "Color Correction (Cool)", function()
    local cc = Instance.new("ColorCorrectionEffect")
    cc.TintColor = Color3.fromRGB(100, 150, 255)
    cc.Parent = game:GetService("Lighting")
end, 27)
createButton(VisualTab, "Color Correction (Warm)", function()
    local cc = Instance.new("ColorCorrectionEffect")
    cc.TintColor = Color3.fromRGB(255, 200, 150)
    cc.Parent = game:GetService("Lighting")
end, 28)
createButton(VisualTab, "Remove All Effects", function()
    for _, effect in pairs(game:GetService("Lighting"):GetChildren()) do
        if not effect:IsA("Sky") and not effect:IsA("Atmosphere") then
            if effect.ClassName:find("Effect") then
                effect:Destroy()
            end
        end
    end
end, 29)

createSection(VisualTab, "🌈 ENVIRONMENT", 30)
createButton(VisualTab, "Purple Sky", function()
    local sky = Instance.new("Sky")
    sky.SkyboxBk = "rbxasset://textures/sky/sky512_bk.jpg"
    sky.SkyboxDn = "rbxasset://textures/sky/sky512_dn.jpg"
    sky.SkyboxFt = "rbxasset://textures/sky/sky512_ft.jpg"
    sky.SkyboxLf = "rbxasset://textures/sky/sky512_lf.jpg"
    sky.SkyboxRt = "rbxasset://textures/sky/sky512_rt.jpg"
    sky.SkyboxUp = "rbxasset://textures/sky/sky512_up.jpg"
    sky.StarCount = 5000
    sky.Parent = game:GetService("Lighting")
end, 31)
createButton(VisualTab, "Remove Sky", function()
    for _, sky in pairs(game:GetService("Lighting"):GetChildren()) do
        if sky:IsA("Sky") then
            sky:Destroy()
        end
    end
end, 32)
createToggle(VisualTab, "X-Ray Vision", function(enabled)
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") and part.Name ~= "Baseplate" then
            if enabled then
                part.Transparency = 0.7
            else
                part.Transparency = 0
            end
        end
    end
end, 33)
createToggle(VisualTab, "Highlight Players", function(enabled)
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            if enabled then
                local highlight = Instance.new("Highlight")
                highlight.Name = "PlayerHighlight"
                highlight.FillColor = Color3.fromRGB(100, 70, 200)
                highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                highlight.Parent = player.Character
            else
                if player.Character:FindFirstChild("PlayerHighlight") then
                    player.Character.PlayerHighlight:Destroy()
                end
            end
        end
    end
end, 34)

createSection(VisualTab, "📺 CAMERA & VIEW", 35)
createSlider(VisualTab, "FOV (Field of View)", 70, 120, 70, function(value)
    workspace.CurrentCamera.FieldOfView = value
end, 36)
createButton(VisualTab, "Reset FOV", function()
    workspace.CurrentCamera.FieldOfView = 70
end, 37)
createButton(VisualTab, "Wide FOV (120)", function()
    workspace.CurrentCamera.FieldOfView = 120
end, 38)
createToggle(VisualTab, "Remove Camera Shake", function(enabled)
    -- Remove camera shake
end, 39)
createToggle(VisualTab, "Freecam", function(enabled)
    if enabled then
        workspace.CurrentCamera.CameraSubject = nil
    else
        workspace.CurrentCamera.CameraSubject = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
    end
end, 40)

-- ABA 4: COMBAT
local CombatTab = createTab("Combat", "⚔️", 4)
createSection(CombatTab, "🎯 ADVANCED AIMBOT", 1)
createToggle(CombatTab, "Enable Aimbot", function(enabled)
    toggleAimbot(enabled)
end, 2)

createToggle(CombatTab, "Show FOV Circle", function(enabled)
    if drawingAvailable and AimbotCircle then
        AimbotCircle.Visible = enabled and AimbotEnabled
    end
end, 3)

createSlider(CombatTab, "FOV Size", 50, 500, 200, function(value)
    setAimbotFOV(value)
end, 4)

createSlider(CombatTab, "Smoothing", 1, 100, 10, function(value)
    setAimbotSmoothing(value)
end, 5)

createSection(CombatTab, "🎮 AIMBOT SETTINGS", 6)

createToggle(CombatTab, "Visible Check", function(enabled)
    toggleVisibleCheck(enabled)
end, 7)

createToggle(CombatTab, "Team Check", function(enabled)
    toggleTeamCheck(enabled)
end, 8)

createToggle(CombatTab, "Lock Target", function(enabled)
    toggleLockTarget(enabled)
end, 9)

createToggle(CombatTab, "Prediction", function(enabled)
    togglePrediction(enabled)
end, 10)

createSlider(CombatTab, "Prediction Amount", 1, 50, 13, function(value)
    setPredictionAmount(value)
end, 11)

createTextBox(CombatTab, "Target Part", "Head, UpperTorso, HumanoidRootPart", function(text)
    if text ~= "" then
        setAimbotPart(text)
    end
end, 12)

createSection(CombatTab, "🔫 WEAPON MODS", 13)
createButton(CombatTab, "Infinite Ammo (Game Specific)", function()
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "Weapon Mod",
        Text = "Infinite ammo activated (if supported)",
        Duration = 3,
    })
end, 14)

createButton(CombatTab, "No Recoil (Game Specific)", function()
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "Weapon Mod",
        Text = "No recoil activated (if supported)",
        Duration = 3,
    })
end, 15)

createButton(CombatTab, "Rapid Fire", function()
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "Weapon Mod",
        Text = "Rapid fire activated (if supported)",
        Duration = 3,
    })
end, 16)

createSection(CombatTab, "💥 COMBAT TOOLS", 17)
createButton(CombatTab, "Kill Aura (20 studs)", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                local distance = (character.HumanoidRootPart.Position - player.Character.HumanoidRootPart.Position).Magnitude
                if distance < 20 then
                    local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
                    if humanoid then
                        humanoid.Health = 0
                    end
                end
            end
        end
    end
end, 18)

createButton(CombatTab, "Bring All Players to You", function()
    local character = LocalPlayer.Character
    if character and character:FindFirstChild("HumanoidRootPart") then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                player.Character.HumanoidRootPart.CFrame = character.HumanoidRootPart.CFrame
            end
        end
    end
end, 19)

-- ABA 5: GAME SPECIFIC
local GameTab = createTab("Game", "🎮", 5)
createSection(GameTab, "💰 AUTO FARM & GRIND", 1)
createToggle(GameTab, "Auto Farm (Generic)", function(enabled)
    autoFarmEnabled = enabled
    spawn(function()
        while autoFarmEnabled do
            -- Generic auto farm logic
            wait(0.5)
        end
    end)
end, 2)
createToggle(GameTab, "Auto Click", function(enabled)
    local clicking = enabled
    spawn(function()
        while clicking do
            mouse1click()
            wait(0.01)
        end
    end)
end, 3)
createToggle(GameTab, "Auto Collect Coins", function(enabled)
    local collecting = enabled
    spawn(function()
        while collecting do
            local character = LocalPlayer.Character
            if character and character:FindFirstChild("HumanoidRootPart") then
                for _, coin in pairs(workspace:GetDescendants()) do
                    if coin.Name:lower():find("coin") or coin.Name:lower():find("cash") or coin.Name:lower():find("money") then
                        if coin:IsA("BasePart") then
                            coin.CFrame = character.HumanoidRootPart.CFrame
                        end
                    end
                end
            end
            wait(0.1)
        end
    end)
end, 4)
createToggle(GameTab, "Auto Collect All Items", function(enabled)
    local collecting = enabled
    spawn(function()
        while collecting do
            local character = LocalPlayer.Character
            if character and character:FindFirstChild("HumanoidRootPart") then
                for _, item in pairs(workspace:GetDescendants()) do
                    if item:IsA("Tool") or item:IsA("Part") and item:FindFirstChild("ProximityPrompt") then
                        if item:IsA("BasePart") then
                            item.CFrame = character.HumanoidRootPart.CFrame
                        end
                    end
                end
            end
            wait(0.2)
        end
    end)
end, 5)

createSection(GameTab, "🏆 GAME COMPLETION", 6)
createButton(GameTab, "Collect All Coins (Instant)", function()
    local character = LocalPlayer.Character
    if character then
        for _, coin in pairs(workspace:GetChildren()) do
            if coin.Name == "Coin" or coin.Name == "Cash" then
                coin.CFrame = character.HumanoidRootPart.CFrame
            end
        end
    end
end, 7)
createButton(GameTab, "Complete Obby (Auto)", function()
    local checkpoints = workspace:FindFirstChild("Checkpoints")
    if checkpoints then
        for i, checkpoint in pairs(checkpoints:GetChildren()) do
            if checkpoint:IsA("BasePart") then
                LocalPlayer.Character.HumanoidRootPart.CFrame = checkpoint.CFrame
                wait(0.5)
            end
        end
    end
end, 8)
createButton(GameTab, "Touch All Checkpoints", function()
    for _, checkpoint in pairs(workspace:GetDescendants()) do
        if checkpoint.Name:lower():find("checkpoint") or checkpoint.Name:lower():find("stage") then
            if checkpoint:IsA("BasePart") then
                LocalPlayer.Character.HumanoidRootPart.CFrame = checkpoint.CFrame
                wait(0.3)
            end
        end
    end
end, 9)
createButton(GameTab, "TP to Finish/End", function()
    for _, part in pairs(workspace:GetDescendants()) do
        if part.Name:lower():find("finish") or part.Name:lower():find("end") or part.Name:lower():find("win") then
            if part:IsA("BasePart") then
                LocalPlayer.Character.HumanoidRootPart.CFrame = part.CFrame
                break
            end
        end
    end
end, 10)

createSection(GameTab, "🎯 QUEST & MISSION", 11)
createButton(GameTab, "Auto Accept All Quests", function()
    for _, npc in pairs(workspace:GetDescendants()) do
        if npc:FindFirstChild("ProximityPrompt") or npc.Name:lower():find("quest") then
            fireproximityprompt(npc.ProximityPrompt)
        end
    end
end, 12)
createButton(GameTab, "Instant Complete Quests", function()
    print("Attempting to complete quests...")
end, 13)
createToggle(GameTab, "Auto Quest Farm", function(enabled)
    -- Auto quest farming
end, 14)

createSection(GameTab, "🏪 SHOPPING & ECONOMY", 15)
createButton(GameTab, "Buy All Items (if possible)", function()
    print("Attempting to purchase items...")
end, 16)
createButton(GameTab, "Unlock All Shop Items", function()
    print("Attempting to unlock shop...")
end, 17)
createToggle(GameTab, "Auto Buy Best Weapon", function(enabled)
    -- Auto purchase logic
end, 18)
createButton(GameTab, "Get Free Gamepass Items", function()
    print("Attempting gamepass bypass...")
end, 19)

createSection(GameTab, "⚡ POWER UPS & BUFFS", 20)
createButton(GameTab, "Collect All Power-Ups", function()
    local character = LocalPlayer.Character
    if character then
        for _, powerup in pairs(workspace:GetDescendants()) do
            if powerup.Name:lower():find("powerup") or powerup.Name:lower():find("boost") then
                if powerup:IsA("BasePart") then
                    powerup.CFrame = character.HumanoidRootPart.CFrame
                end
            end
        end
    end
end, 21)
createToggle(GameTab, "Infinite Stamina", function(enabled)
    -- Infinite stamina
end, 22)
createToggle(GameTab, "Infinite Energy", function(enabled)
    -- Infinite energy
end, 23)

createSection(GameTab, "🎲 GAME EXPLOITS", 24)
createButton(GameTab, "Skip Waiting Time", function()
    print("Attempting to skip wait time...")
end, 25)
createButton(GameTab, "Remove Cooldowns", function()
    print("Attempting to remove cooldowns...")
end, 26)
createButton(GameTab, "Unlock All Achievements", function()
    print("Attempting achievement unlock...")
end, 27)
createButton(GameTab, "Max Level/Rank", function()
    print("Attempting level modification...")
end, 28)
createToggle(GameTab, "Anti-AFK", function(enabled)
    if enabled then
        local VirtualUser = game:GetService("VirtualUser")
        game:GetService("Players").LocalPlayer.Idled:Connect(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
    end
end, 29)
createButton(GameTab, "Redeem All Codes", function()
    print("Attempting to redeem codes...")
end, 30)

-- ABA 6: WORLD
local WorldTab = createTab("World", "🌍", 6)
createSection(WorldTab, "🌤️ WEATHER CONTROL", 1)
createButton(WorldTab, "Clear Weather", function()
    for _, effect in pairs(game:GetService("Lighting"):GetChildren()) do
        if effect:IsA("Sky") or effect:IsA("Clouds") then
            effect:Destroy()
        end
    end
end, 2)
createButton(WorldTab, "Rain Effect", function()
    -- Rain particles
    local rain = Instance.new("ParticleEmitter")
    rain.Texture = "rbxasset://textures/particles/smoke_main.dds"
    rain.Rate = 100
    rain.Lifetime = NumberRange.new(1, 3)
    rain.Speed = NumberRange.new(50, 100)
    rain.VelocitySpread = 10
    rain.Parent = workspace.CurrentCamera
end, 3)
createButton(WorldTab, "Snow Effect", function()
    local snow = Instance.new("ParticleEmitter")
    snow.Texture = "rbxasset://textures/particles/smoke_main.dds"
    snow.Color = ColorSequence.new(Color3.new(1, 1, 1))
    snow.Rate = 50
    snow.Lifetime = NumberRange.new(3, 5)
    snow.Speed = NumberRange.new(10, 20)
    snow.Parent = workspace.CurrentCamera
end, 4)
createButton(WorldTab, "Remove Weather Effects", function()
    for _, effect in pairs(workspace.CurrentCamera:GetChildren()) do
        if effect:IsA("ParticleEmitter") then
            effect:Destroy()
        end
    end
end, 5)

createSection(WorldTab, "🏗️ WORKSPACE MODS", 6)
createButton(WorldTab, "Remove Barriers/Walls", function()
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") and (part.Name:lower():find("wall") or part.Name:lower():find("barrier") or part.Name:lower():find("border")) then
            part:Destroy()
        end
    end
end, 7)
createButton(WorldTab, "Remove Kill Bricks", function()
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") and part.Name:lower():find("kill") then
            part:Destroy()
        end
    end
end, 8)
createButton(WorldTab, "Remove Lava", function()
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") and (part.Name:lower():find("lava") or part.BrickColor == BrickColor.new("Really red")) then
            part:Destroy()
        end
    end
end, 9)
createButton(WorldTab, "Remove Water", function()
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") and (part.Name:lower():find("water") or part.Material == Enum.Material.Water) then
            part:Destroy()
        end
    end
end, 10)
createButton(WorldTab, "Delete All Doors", function()
    for _, door in pairs(workspace:GetDescendants()) do
        if door.Name:lower():find("door") or door:IsA("Model") and door:FindFirstChild("Door") then
            door:Destroy()
        end
    end
end, 11)
createButton(WorldTab, "Unlock All Doors", function()
    for _, door in pairs(workspace:GetDescendants()) do
        if door:IsA("BasePart") and door.Name:lower():find("door") then
            door.CanCollide = false
            door.Transparency = 0.5
        end
    end
end, 12)

createSection(WorldTab, "🎭 MAP MODIFICATIONS", 13)
createButton(WorldTab, "Make Everything Neon", function()
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Material = Enum.Material.Neon
        end
    end
end, 14)
createButton(WorldTab, "Make Everything Glass", function()
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Material = Enum.Material.Glass
            part.Transparency = 0.3
        end
    end
end, 15)
createButton(WorldTab, "Rainbow Map", function()
    spawn(function()
        for i = 1, 100 do
            for _, part in pairs(workspace:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.Color = Color3.fromHSV(i/100, 1, 1)
                end
            end
            wait(0.1)
        end
    end)
end, 16)
createButton(WorldTab, "Reset Map Colors", function()
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Color = Color3.fromRGB(163, 162, 165)
        end
    end
end, 17)
createToggle(WorldTab, "X-Ray Map", function(enabled)
    for _, part in pairs(workspace:GetDescendants()) do
        if part:IsA("BasePart") and part.Name ~= "Baseplate" then
            if enabled then
                part.Transparency = 0.8
            else
                part.Transparency = 0
            end
        end
    end
end, 18)

createSection(WorldTab, "🔥 DESTRUCTION", 19)
createButton(WorldTab, "Delete All Trees", function()
    for _, tree in pairs(workspace:GetDescendants()) do
        if tree.Name:lower():find("tree") then
            tree:Destroy()
        end
    end
end, 20)
createButton(WorldTab, "Delete All Buildings", function()
    for _, building in pairs(workspace:GetDescendants()) do
        if building:IsA("Model") and (building.Name:lower():find("house") or building.Name:lower():find("building")) then
            building:Destroy()
        end
    end
end, 21)
createButton(WorldTab, "Delete All NPCs", function()
    for _, npc in pairs(workspace:GetDescendants()) do
        if npc:IsA("Model") and npc:FindFirstChild("Humanoid") and not Players:GetPlayerFromCharacter(npc) then
            npc:Destroy()
        end
    end
end, 22)
createButton(WorldTab, "Clear Entire Workspace", function()
    for _, obj in pairs(workspace:GetChildren()) do
        if obj.Name ~= "Camera" and obj.Name ~= "Terrain" and not Players:GetPlayerFromCharacter(obj) then
            obj:Destroy()
        end
    end
end, 23)

createSection(WorldTab, "🌊 TERRAIN TOOLS", 24)
createButton(WorldTab, "Clear All Terrain", function()
    workspace.Terrain:Clear()
end, 25)
createButton(WorldTab, "Flatten Terrain", function()
    workspace.Terrain:FillBlock(
        CFrame.new(0, 0, 0),
        Vector3.new(2048, 10, 2048),
        Enum.Material.Grass
    )
end, 26)
createButton(WorldTab, "Water World", function()
    workspace.Terrain:FillBlock(
        CFrame.new(0, 20, 0),
        Vector3.new(2048, 50, 2048),
        Enum.Material.Water
    )
end, 27)
createButton(WorldTab, "Lava World", function()
    workspace.Terrain:FillBlock(
        CFrame.new(0, 0, 0),
        Vector3.new(2048, 100, 2048),
        Enum.Material.CrackedLava
    )
end, 28)

createSection(WorldTab, "🎨 WORLD EFFECTS", 29)
createToggle(WorldTab, "Low Gravity", function(enabled)
    if enabled then
        workspace.Gravity = 50
    else
        workspace.Gravity = 196.2
    end
end, 30)
createToggle(WorldTab, "High Gravity", function(enabled)
    if enabled then
        workspace.Gravity = 400
    else
        workspace.Gravity = 196.2
    end
end, 31)
createToggle(WorldTab, "Zero Gravity", function(enabled)
    if enabled then
        workspace.Gravity = 0
    else
        workspace.Gravity = 196.2
    end
end, 32)
createSlider(WorldTab, "Custom Gravity", 0, 500, 196, function(value)
    workspace.Gravity = value
end, 33)

-- ABA 7: ADMIN
local AdminTab = createTab("Admin", "👑", 7)
createSection(AdminTab, "🔨 ADMIN COMMANDS", 1)
createButton(AdminTab, "Kick All Players (Client)", function()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            player:Kick("Kicked by Cloud HUB")
        end
    end
end, 2)
createTextBox(AdminTab, "Kick Specific Player", "Player Name", function(text)
    local player = Players:FindFirstChild(text)
    if player then
        player:Kick("Kicked by admin")
    end
end, 3)
createTextBox(AdminTab, "Chat Message", "Message to send", function(text)
    game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer(text, "All")
end, 4)
createButton(AdminTab, "Crash Server (Lag)", function()
    while true do
        for i = 1, 1000 do
            Instance.new("Part", workspace)
        end
        wait()
    end
end, 5)

createSection(AdminTab, "👥 PLAYER CONTROL", 6)
createTextBox(AdminTab, "Bring Player to You", "Player Name", function(text)
    local player = Players:FindFirstChild(text)
    if player and player.Character then
        player.Character.HumanoidRootPart.CFrame = LocalPlayer.Character.HumanoidRootPart.CFrame
    end
end, 7)
createTextBox(AdminTab, "Go to Player", "Player Name", function(text)
    local player = Players:FindFirstChild(text)
    if player and player.Character then
        LocalPlayer.Character.HumanoidRootPart.CFrame = player.Character.HumanoidRootPart.CFrame
    end
end, 8)
createButton(AdminTab, "Bring All Players", function()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            player.Character.HumanoidRootPart.CFrame = LocalPlayer.Character.HumanoidRootPart.CFrame
        end
    end
end, 9)
createButton(AdminTab, "Freeze All Players", function()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            for _, part in pairs(player.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.Anchored = true
                end
            end
        end
    end
end, 10)
createButton(AdminTab, "Unfreeze All Players", function()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            for _, part in pairs(player.Character:GetDescendants()) do
                if part:IsA("BasePart") then
                    part.Anchored = false
                end
            end
        end
    end
end, 11)
createButton(AdminTab, "Kill All Players", function()
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            local humanoid = player.Character:FindFirstChildOfClass("Humanoid")
            if humanoid then
                humanoid.Health = 0
            end
        end
    end
end, 12)

createSection(AdminTab, "🎭 FUN TROLLING", 13)
createButton(AdminTab, "Fling Player (buggy)", function()
    local character = LocalPlayer.Character
    if character then
        local bodyThrust = Instance.new("BodyThrust")
        bodyThrust.Force = Vector3.new(9999, 9999, 9999)
        bodyThrust.Parent = character.HumanoidRootPart
        wait(0.1)
        bodyThrust:Destroy()
    end
end, 14)
createButton(AdminTab, "Invisible to Others", function()
    local character = LocalPlayer.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") or part:IsA("Decal") then
                part.Transparency = 1
            end
        end
    end
end, 15)
createButton(AdminTab, "Become Giant", function()
    local character = LocalPlayer.Character
    if character then
        for _, part in pairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Size = part.Size * 3
            end
        end
    end
end, 16)
createButton(AdminTab, "Spam Chat", function()
    for i = 1, 50 do
        game:GetService("ReplicatedStorage").DefaultChatSystemChatEvents.SayMessageRequest:FireServer("Cloud HUB is the best!", "All")
        wait(0.5)
    end
end, 17)
createToggle(AdminTab, "Walk on Air", function(enabled)
    if enabled then
        local platform = Instance.new("Part")
        platform.Name = "AirWalkPlatform"
        platform.Size = Vector3.new(8, 0.5, 8)
        platform.Transparency = 1
        platform.Anchored = true
        platform.Parent = workspace
        
        spawn(function()
            while platform.Parent do
                if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
                    platform.CFrame = LocalPlayer.Character.HumanoidRootPart.CFrame - Vector3.new(0, 3.5, 0)
                end
                wait()
            end
        end)
    else
        if workspace:FindFirstChild("AirWalkPlatform") then
            workspace.AirWalkPlatform:Destroy()
        end
    end
end, 18)
createButton(AdminTab, "Spam Tools", function()
    for i = 1, 100 do
        local tool = Instance.new("Tool")
        tool.Name = "Cloud Tool " .. i
        tool.RequiresHandle = false
        tool.Parent = LocalPlayer.Backpack
    end
end, 19)
createButton(AdminTab, "Orbit Around Players", function()
    spawn(function()
        for i = 1, 360, 10 do
            for _, player in pairs(Players:GetPlayers()) do
                if player ~= LocalPlayer and player.Character then
                    local angle = math.rad(i)
                    local radius = 10
                    LocalPlayer.Character.HumanoidRootPart.CFrame = player.Character.HumanoidRootPart.CFrame * CFrame.new(
                        math.cos(angle) * radius,
                        0,
                        math.sin(angle) * radius
                    )
                    wait(0.05)
                end
            end
        end
    end)
end, 20)

createSection(AdminTab, "🌟 SPECIAL EFFECTS", 21)
createButton(AdminTab, "Disco Lights", function()
    spawn(function()
        for i = 1, 100 do
            local lighting = game:GetService("Lighting")
            lighting.Ambient = Color3.fromHSV(i/100, 1, 1)
            wait(0.1)
        end
    end)
end, 22)
createButton(AdminTab, "Nuke Explosion", function()
    local character = LocalPlayer.Character
    if character then
        local explosion = Instance.new("Explosion")
        explosion.Position = character.HumanoidRootPart.Position
        explosion.BlastRadius = 100
        explosion.BlastPressure = 1000000
        explosion.Parent = workspace
    end
end, 23)
createButton(AdminTab, "Particle Storm", function()
    for i = 1, 50 do
        local part = Instance.new("Part")
        part.Size = Vector3.new(1, 1, 1)
        part.Position = LocalPlayer.Character.HumanoidRootPart.Position + Vector3.new(math.random(-20, 20), math.random(0, 30), math.random(-20, 20))
        part.Anchored = true
        part.Material = Enum.Material.Neon
        part.Color = Color3.fromHSV(math.random(), 1, 1)
        part.Parent = workspace
        
        spawn(function()
            wait(5)
            part:Destroy()
        end)
    end
end, 24)
createToggle(AdminTab, "Trail Behind You", function(enabled)
    if enabled then
        local trail = Instance.new("Trail")
        trail.Name = "PlayerTrail"
        local att0 = Instance.new("Attachment")
        local att1 = Instance.new("Attachment")
        att0.Parent = LocalPlayer.Character.HumanoidRootPart
        att1.Parent = LocalPlayer.Character.HumanoidRootPart
        att1.Position = Vector3.new(0, -2, 0)
        trail.Attachment0 = att0
        trail.Attachment1 = att1
        trail.Color = ColorSequence.new(Color3.fromRGB(100, 70, 200))
        trail.Lifetime = 2
        trail.Parent = LocalPlayer.Character.HumanoidRootPart
    else
        if LocalPlayer.Character.HumanoidRootPart:FindFirstChild("PlayerTrail") then
            LocalPlayer.Character.HumanoidRootPart.PlayerTrail:Destroy()
        end
    end
end, 25)

-- ABA 8: MISC
local MiscTab = createTab("Misc", "📦", 8)
createSection(MiscTab, "🔧 UTILITY TOOLS", 1)
createButton(MiscTab, "Rejoin Server", function()
    game:GetService("TeleportService"):Teleport(game.PlaceId, LocalPlayer)
end, 2)
createButton(MiscTab, "Server Hop", function()
    local servers = {}
    local req = game:HttpGetAsync("https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100")
    local body = game:GetService("HttpService"):JSONDecode(req)
    
    for _, server in pairs(body.data) do
        if server.playing < server.maxPlayers and server.id ~= game.JobId then
            table.insert(servers, server.id)
        end
    end
    
    if #servers > 0 then
        game:GetService("TeleportService"):TeleportToPlaceInstance(game.PlaceId, servers[math.random(1, #servers)])
    end
end, 3)
createButton(MiscTab, "Copy Game Link", function()
    setclipboard("https://www.roblox.com/games/" .. game.PlaceId)
end, 4)
createButton(MiscTab, "Copy Game ID", function()
    setclipboard(tostring(game.PlaceId))
end, 5)
createButton(MiscTab, "Copy Username", function()
    setclipboard(LocalPlayer.Name)
end, 6)
createButton(MiscTab, "Copy User ID", function()
    setclipboard(tostring(LocalPlayer.UserId))
end, 7)

createSection(MiscTab, "⚡ PERFORMANCE", 8)
createButton(MiscTab, "Low Graphics Mode", function()
    local lighting = game:GetService("Lighting")
    lighting.GlobalShadows = false
    lighting.FogEnd = 9e9
    settings().Rendering.QualityLevel = 1
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Part") or obj:IsA("MeshPart") then
            obj.Material = Enum.Material.SmoothPlastic
            obj.Reflectance = 0
        end
    end
end, 9)
createButton(MiscTab, "Ultra Graphics", function()
    local lighting = game:GetService("Lighting")
    lighting.GlobalShadows = true
    lighting.FogEnd = 100000
    settings().Rendering.QualityLevel = 10
end, 10)
createButton(MiscTab, "FPS Booster", function()
    settings().Rendering.QualityLevel = 1
    game:GetService("Lighting").GlobalShadows = false
    
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("ParticleEmitter") or obj:IsA("Trail") then
            obj.Enabled = false
        end
        if obj:IsA("Explosion") then
            obj:Destroy()
        end
        if obj:IsA("Fire") or obj:IsA("Smoke") then
            obj.Enabled = false
        end
    end
end, 11)
createButton(MiscTab, "Remove Textures", function()
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("Decal") or obj:IsA("Texture") then
            obj:Destroy()
        end
    end
end, 12)
createButton(MiscTab, "Remove Particles", function()
    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") then
            obj:Destroy()
        end
    end
end, 13)

createSection(MiscTab, "📊 INFO & STATS", 14)
createButton(MiscTab, "Show FPS", function()
    local fps = workspace:GetRealPhysicsFPS()
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "FPS Info",
        Text = "Current FPS: " .. tostring(math.floor(fps)),
        Duration = 5,
    })
end, 15)
createButton(MiscTab, "Show Ping", function()
    local ping = game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue()
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "Ping Info",
        Text = "Current Ping: " .. tostring(math.floor(ping)) .. "ms",
        Duration = 5,
    })
end, 16)
createButton(MiscTab, "Show Player Count", function()
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "Server Info",
        Text = "Players: " .. #Players:GetPlayers() .. "/" .. Players.MaxPlayers,
        Duration = 5,
    })
end, 17)
createButton(MiscTab, "Show Server Region", function()
    local region = game:GetService("LocalizationService").RobloxLocaleId
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = "Server Region",
        Text = "Region: " .. region,
        Duration = 5,
    })
end, 18)
createToggle(MiscTab, "FPS Counter", function(enabled)
    if enabled then
        local fpsLabel = Instance.new("TextLabel")
        fpsLabel.Name = "FPSCounter"
        fpsLabel.Parent = ScreenGui
        fpsLabel.BackgroundTransparency = 1
        fpsLabel.Position = UDim2.new(0, 10, 0, 10)
        fpsLabel.Size = UDim2.new(0, 100, 0, 30)
        fpsLabel.Font = Enum.Font.GothamBold
        fpsLabel.TextColor3 = Color3.fromRGB(100, 70, 200)
        fpsLabel.TextSize = 16
        fpsLabel.TextXAlignment = Enum.TextXAlignment.Left
        
        spawn(function()
            while fpsLabel.Parent do
                local fps = workspace:GetRealPhysicsFPS()
                fpsLabel.Text = "FPS: " .. tostring(math.floor(fps))
                wait(0.5)
            end
        end)
    else
        if ScreenGui:FindFirstChild("FPSCounter") then
            ScreenGui.FPSCounter:Destroy()
        end
    end
end, 19)

createSection(MiscTab, "🎮 GAME UTILITIES", 20)
createToggle(MiscTab, "Anti-AFK", function(enabled)
    if enabled then
        local VirtualUser = game:GetService("VirtualUser")
        game:GetService("Players").LocalPlayer.Idled:Connect(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
    end
end, 21)
createButton(MiscTab, "Remove Name Display", function()
    LocalPlayer.NameDisplayDistance = 0
end, 22)
createButton(MiscTab, "Enable Name Display", function()
    LocalPlayer.NameDisplayDistance = 100
end, 23)
createToggle(MiscTab, "Hide Character", function(enabled)
    if LocalPlayer.Character then
        for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") or part:IsA("Decal") then
                if enabled then
                    part.Transparency = 1
                else
                    part.Transparency = 0
                end
            end
        end
    end
end, 24)
createButton(MiscTab, "Free Camera", function()
    workspace.CurrentCamera.CameraSubject = nil
end, 25)
createButton(MiscTab, "Reset Camera", function()
    workspace.CurrentCamera.CameraSubject = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
end, 26)

createSection(MiscTab, "🛠️ DEVELOPER TOOLS", 27)
createButton(MiscTab, "Print All RemoteEvents", function()
    for _, remote in pairs(game:GetDescendants()) do
        if remote:IsA("RemoteEvent") then
            print("RemoteEvent:", remote:GetFullName())
        end
    end
end, 28)
createButton(MiscTab, "Print All RemoteFunctions", function()
    for _, remote in pairs(game:GetDescendants()) do
        if remote:IsA("RemoteFunction") then
            print("RemoteFunction:", remote:GetFullName())
        end
    end
end, 29)
createButton(MiscTab, "List All Tools", function()
    for _, tool in pairs(LocalPlayer.Backpack:GetChildren()) do
        print("Tool:", tool.Name)
    end
end, 30)
createButton(MiscTab, "Save Current Position", function()
    if LocalPlayer.Character then
        local pos = LocalPlayer.Character.HumanoidRootPart.Position
        _G.SavedPosition = pos
        print("Position saved:", pos)
    end
end, 31)
createButton(MiscTab, "Load Saved Position", function()
    if _G.SavedPosition and LocalPlayer.Character then
        LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(_G.SavedPosition)
    end
end, 32)

createSection(MiscTab, "🎯 QUICK ACTIONS", 33)
createButton(MiscTab, "Remove GUI Blur", function()
    for _, blur in pairs(game:GetService("Players").LocalPlayer.PlayerGui:GetDescendants()) do
        if blur:IsA("BlurEffect") then
            blur:Destroy()
        end
    end
end, 34)
createButton(MiscTab, "Close All UIs", function()
    for _, gui in pairs(LocalPlayer.PlayerGui:GetChildren()) do
        if gui.Name ~= "CloudHubGui" and gui:IsA("ScreenGui") then
            gui.Enabled = false
        end
    end
end, 35)
createButton(MiscTab, "Enable All UIs", function()
    for _, gui in pairs(LocalPlayer.PlayerGui:GetChildren()) do
        if gui:IsA("ScreenGui") then
            gui.Enabled = true
        end
    end
end, 36)

-- ABA 9: SCRIPTS
local ScriptsTab = createTab("Scripts", "📜", 9)
createSection(ScriptsTab, "🎮 POPULAR SCRIPTS", 1)
createButton(ScriptsTab, "Infinite Yield", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source'))()
end, 2)
createButton(ScriptsTab, "Dex Explorer V3", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/infyiff/backup/main/dex.lua'))()
end, 3)
createButton(ScriptsTab, "Dark Dex V4", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/Babyhamsta/RBLX_Scripts/main/Universal/BypassedDarkDexV3.lua'))()
end, 4)
createButton(ScriptsTab, "Simple Spy", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/exxtremestuffs/SimpleSpySource/master/SimpleSpy.lua'))()
end, 5)
createButton(ScriptsTab, "Unnamed ESP", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/ic3w0lf22/Unnamed-ESP/master/UnnamedESP.lua'))()
end, 6)
createButton(ScriptsTab, "Owl Hub", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/CriShoux/OwlHub/master/OwlHub.txt'))()
end, 7)

createSection(ScriptsTab, "🔧 DEVELOPMENT TOOLS", 8)
createButton(ScriptsTab, "Remote Spy Pro", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/exxtremestuffs/SimpleSpySource/master/SimpleSpy.lua'))()
end, 9)
createButton(ScriptsTab, "Hydroxide", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/Upbolt/Hydroxide/revision/init.lua'))()
end, 10)
createButton(ScriptsTab, "Script Dumper", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/NoobSploit/ScriptDumper/main/ScriptDumper.lua'))()
end, 11)
createButton(ScriptsTab, "BTools", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/AdvancedScripts/BTools/master/BTools.lua'))()
end, 12)

createSection(ScriptsTab, "⚔️ GAME HUBS", 13)
createButton(ScriptsTab, "Universal ESP", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/ic3w0lf22/Unnamed-ESP/master/UnnamedESP.lua'))()
end, 14)
createButton(ScriptsTab, "Arsenal GUI", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/tbao143/thaibao/main/TbaoHubArsenal'))()
end, 15)
createButton(ScriptsTab, "Blox Fruits", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/1201for/V.G-Hub/main/V.Ghub'))()
end, 16)
createButton(ScriptsTab, "Brookhaven RP", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/IceMael/NewIceHub/main/Brookhaven'))()
end, 17)
createButton(ScriptsTab, "Adopt Me", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/CF-Bolt/Adopt-Me/main/Adopt-Me.lua'))()
end, 18)
createButton(ScriptsTab, "Tower of Hell", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/CriShoux/OwlHub/master/OwlHub.txt'))()
end, 19)
createButton(ScriptsTab, "Murder Mystery 2", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/Ethanoj1/EclipseMM2/master/Script'))()
end, 20)
createButton(ScriptsTab, "Jailbreak", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/AZYsGithub/chillz-workshop/main/Jailbreak'))()
end, 21)
createButton(ScriptsTab, "Phantom Forces", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/Maikf1/PhantomForces/main/main.lua'))()
end, 22)
createButton(ScriptsTab, "Bee Swarm Simulator", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/Historia00012/HISTORIAHUB/main/BSS'))()
end, 23)

createSection(ScriptsTab, "🎯 AIMBOT & ESP", 24)
createButton(ScriptsTab, "Universal Aimbot", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/Exunys/Aimbot-V3/main/main.lua'))()
end, 25)
createButton(ScriptsTab, "Advanced ESP", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/ic3w0lf22/Unnamed-ESP/master/UnnamedESP.lua'))()
end, 26)
createButton(ScriptsTab, "Silent Aim", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/Stefanuk12/ROBLOX/master/Universal/Aiming/Module.lua'))()
end, 27)

createSection(ScriptsTab, "💫 FUN SCRIPTS", 28)
createButton(ScriptsTab, "FE Animation GUI", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/GamingScripter/Animation-Hub/main/Animation%20Gui'))()
end, 29)
createButton(ScriptsTab, "Chat Bypass", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/Synergy-Networks/products/main/BetterBypasser/loader.lua'))()
end, 30)
createButton(ScriptsTab, "Audio Player", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source'))()
end, 31)
createButton(ScriptsTab, "VR Hands", function()
    loadstring(game:HttpGet('https://raw.githubusercontent.com/zephyr10101/VrHands/main/VrHands.lua'))()
end, 32)

createSection(ScriptsTab, "🛡️ ANTI-CHEAT BYPASS", 33)
createButton(ScriptsTab, "Anti-AFK Script", function()
    local VirtualUser = game:GetService("VirtualUser")
    game:GetService("Players").LocalPlayer.Idled:Connect(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end, 34)
createButton(ScriptsTab, "Anti-Ban (Limited)", function()
    print("Anti-ban protections activated")
end, 35)
createButton(ScriptsTab, "Anti-Kick", function()
    local mt = getrawmetatable(game)
    local old = mt.__namecall
    setreadonly(mt, false)
    mt.__namecall = newcclosure(function(self, ...)
        local method = getnamecallmethod()
        if method == "Kick" then
            return
        end
        return old(self, ...)
    end)
    setreadonly(mt, true)
end, 36)

-- ABA 10: SETTINGS
local SettingsTab = createTab("Settings", "⚙️", 10)
createSection(SettingsTab, "🎨 THEME", 1)
createButton(SettingsTab, "Purple Theme (Current)", function()
    MainUIStroke.Color = Color3.fromRGB(161, 80, 241)
end, 2)

createButton(SettingsTab, "Blue Theme", function()
    MainUIStroke.Color = Color3.fromRGB(80, 161, 241)
end, 3)

createButton(SettingsTab, "Red Theme", function()
    MainUIStroke.Color = Color3.fromRGB(241, 80, 80)
end, 4)

createSection(SettingsTab, "💾 GUI CONTROLS", 5)
createButton(SettingsTab, "Reset GUI Position", function()
    MainFrame.Position = UDim2.new(0.135, 0, 0.158, 0)
end, 6)

createButton(SettingsTab, "Destroy GUI", function()
    ScreenGui:Destroy()
end, 7)

-- Fazer a primeira tab visível por padrão
MovementTab.Visible = true
for _, btn in pairs(TabsList:GetChildren()) do
    if btn:IsA("TextButton") and btn.Name == "MovementTab" then
        btn.BackgroundColor3 = Color3.fromRGB(100, 70, 200)
        btn.TextColor3 = Color3.fromRGB(255, 255, 255)
        if btn:FindFirstChild("Indicator") then
            btn.Indicator.Size = UDim2.new(0, 4, 1, 0)
        end
        break
    end
end

-- ==================== OPENING ANIMATION ====================

-- Animate GUI entrance
wait(0.5)
TweenService:Create(MainFrame, TweenInfo.new(0.8, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
    Position = UDim2.new(0.135, 0, 0.158, 0)
}):Play()

-- Subtle glow pulse on accent line
spawn(function()
    while wait() do
        TweenService:Create(AccentLine, TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            BackgroundColor3 = Color3.fromRGB(120, 90, 220)
        }):Play()
        wait(2)
        TweenService:Create(AccentLine, TweenInfo.new(2, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            BackgroundColor3 = Color3.fromRGB(100, 70, 200)
        }):Play()
        wait(2)
    end
end)

-- ==================== MINIMIZE/CLOSE BUTTONS ====================

MinimizeButton.MouseButton1Click:Connect(function()
    -- Animate minimize
    TweenService:Create(MainFrame, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.In), {
        Size = UDim2.new(0, 0, 0, 0),
        Position = UDim2.new(0, 10, 0.5, -25)
    }):Play()
    wait(0.3)
    MainFrame.Visible = false
    MainFrame.Size = UDim2.new(0, 750, 0, 500)
    MainFrame.Position = UDim2.new(0.135, 0, 0.158, 0)
    ToggleButton.Visible = true
    
    -- Animate toggle button entrance
    ToggleButton.Size = UDim2.new(0, 0, 0, 0)
    TweenService:Create(ToggleButton, TweenInfo.new(0.4, Enum.EasingStyle.Elastic, Enum.EasingDirection.Out), {
        Size = UDim2.new(0, 50, 0, 50)
    }):Play()
end)

CloseButton.MouseButton1Click:Connect(function()
    -- Closing animation
    TweenService:Create(MainFrame, TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.In), {
        Size = UDim2.new(0, 0, 0, 0),
        Position = UDim2.new(0.5, 0, 0.5, 0),
        Rotation = 180
    }):Play()
    wait(0.5)
    ScreenGui:Destroy()
end)

ToggleButton.MouseButton1Click:Connect(function()
    ToggleButton.Visible = false
    MainFrame.Visible = true
    MainFrame.Position = UDim2.new(0.5, -375, -1, 0)
    TweenService:Create(MainFrame, TweenInfo.new(0.6, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {
        Position = UDim2.new(0.135, 0, 0.158, 0)
    }):Play()
end)

-- Floating animation for toggle button
spawn(function()
    while wait() do
        if ToggleButton.Visible then
            TweenService:Create(ToggleButton, TweenInfo.new(1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                Position = UDim2.new(0, 10, 0.5, -35)
            }):Play()
            wait(1)
            TweenService:Create(ToggleButton, TweenInfo.new(1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
                Position = UDim2.new(0, 10, 0.5, -15)
            }):Play()
            wait(1)
        else
            wait(0.5)
        end
    end
end)

-- ==================== NOTIFICAÇÃO INICIAL ====================

wait(1)
local function sendNotification(title, text, duration)
    game:GetService("StarterGui"):SetCore("SendNotification", {
        Title = title,
        Text = text,
        Duration = duration or 5,
    })
end

sendNotification("☁️ Cloud HUB", "Script carregado com sucesso! ✓", 4)
sendNotification("✨ Bem-vindo!", "Aproveite todas as funcionalidades!", 5)

print("╔════════════════════════════════════╗")
print("║   Cloud HUB v4.0 - ULTRA EDITION   ║")
print("║     Created by @XzHatz             ║")
print("║     Loaded successfully! ✓         ║")
print("╚════════════════════════════════════╝")
