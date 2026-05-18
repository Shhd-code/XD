-- [[ FFQ RGB | Color3/Color2 Version for Shahad ]]

local UserInputService = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local SCRIPT_NAME = "FFQ RGB 🌈"
local GUI_NAME = "FFQ_Interface_RGB"

local function getGuiParent()
    local ok, hui = pcall(function()
        if gethui then return gethui() end
        return nil
    end)
    if ok and hui then return hui end
    return game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui")
end

local GuiParent = getGuiParent()

for _, child in ipairs(GuiParent:GetChildren()) do
    if child.Name == GUI_NAME then child:Destroy() end
end

local Remote = ReplicatedStorage:FindFirstChild("ApplyTitle")

local ScreenGui = Instance.new("ScreenGui", GuiParent)
ScreenGui.Name = GUI_NAME
ScreenGui.ResetOnSpawn = false

local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.new(0, 320, 0, 230)
Main.Position = UDim2.new(0, 80, 0.5, -115)
Main.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 12)

local Header = Instance.new("Frame", Main)
Header.Size = UDim2.new(1, 0, 0, 38)
Header.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 12)

local TitleLabel = Instance.new("TextLabel", Header)
TitleLabel.Size = UDim2.new(1, -20, 1, 0)
TitleLabel.Position = UDim2.new(0, 14, 0, 0)
TitleLabel.Text = SCRIPT_NAME
TitleLabel.TextColor3 = Color3.new(1, 1, 1)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Font = Enum.Font.GothamBold
TitleLabel.TextSize = 17
TitleLabel.TextXAlignment = Enum.TextXAlignment.Left

-- [ وظيفة السحب ]
do
    local dragging, dragStart, startPos = false, nil, nil
    Header.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = input.Position; startPos = Main.Position
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            Main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        end
    end)
    Header.InputEnded:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then dragging = false end end)
end

local Body = Instance.new("Frame", Main)
Body.Size = UDim2.new(1, -20, 1, -48)
Body.Position = UDim2.new(0, 10, 0, 44)
Body.BackgroundTransparency = 1
Instance.new("UIListLayout", Body).Padding = UDim.new(0, 8)

local activeLoops = {}

local function makeSlot(index, defaultText)
    local Row = Instance.new("Frame", Body)
    Row.Size = UDim2.new(1, 0, 0, 38); Row.BackgroundTransparency = 1

    local Box = Instance.new("TextBox", Row)
    Box.Size = UDim2.new(1, -94, 1, 0); Box.BackgroundColor3 = Color3.fromRGB(10, 10, 15); Box.Text = defaultText
    Box.TextColor3 = Color3.new(1, 1, 1); Instance.new("UICorner", Box)

    local Action = Instance.new("TextButton", Row)
    Action.Size = UDim2.new(0, 88, 1, 0); Action.Position = UDim2.new(1, -88, 0, 0)
    Action.BackgroundColor3 = Color3.fromRGB(34, 197, 94); Action.Text = "START"; Action.TextColor3 = Color3.new(1, 1, 1)
    Instance.new("UICorner", Action)

    Action.MouseButton1Click:Connect(function()
        if activeLoops[index] then
            activeLoops[index] = false
            Action.Text = "START"; Action.BackgroundColor3 = Color3.fromRGB(34, 197, 94)
        else
            activeLoops[index] = true
            Action.Text = "STOP"; Action.BackgroundColor3 = Color3.fromRGB(239, 68, 68)
            
            task.spawn(function()
                local t = 0
                while activeLoops[index] do
                    t = t + 0.1
                    -- توليد لون Color3 حقيقي
                    local dynamicColor = Color3.fromHSV(tick() % 5 / 5, 1, 1)
                    
                    pcall(function()
                        -- هنا التعديل الجوهري: نرسل النص كأرجومنت أول، واللون كأرجومنت ثاني
                        -- جربت لكِ الطريقتين الأكثر شيوعاً في المابات:
                        Remote:FireServer(Box.Text, dynamicColor) -- الطريقة الأولى
                        -- Remote:FireServer({["Text"] = Box.Text, ["Color"] = dynamicColor}) -- الطريقة الثانية (اختيارية)
                    end)
                    task.wait(0.2)
                end
            end)
        end
    end)
end

makeSlot(1, "FFQ ON TOP")
makeSlot(2, "HAHAHA")
makeSlot(3, "GG BABY")

local Toggle = Instance.new("TextButton", ScreenGui)
Toggle.Size = UDim2.new(0, 40, 0, 40); Toggle.Position = UDim2.new(0, 20, 0, 120)
Toggle.BackgroundColor3 = Color3.fromRGB(168, 85, 247); Toggle.Text = "FFQ"; Instance.new("UICorner", Toggle).CornerRadius = UDim.new(1, 0)
Toggle.MouseButton1Click:Connect(function() Main.Visible = not Main.Visible end)

print("✅ تم تعديل السكربت ليرسل Color3 بدلاً من أكواد النص!")
