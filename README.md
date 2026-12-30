
-- SPEED HACK | DELTA EXECUTOR

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local speed = 16

local gui = Instance.new("ScreenGui")
gui.Name = "SpeedHack"
gui.ResetOnSpawn = false
gui.Parent = game:GetService("CoreGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 230, 0, 170)
frame.Position = UDim2.new(0.5, -115, 0.5, -85)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
frame.Active = true
frame.Draggable = true
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundTransparency = 1
title.Text = "⚡ SPEED HACK"
title.TextColor3 = Color3.new(1, 1, 1)
title.TextScaled = true
title.Parent = frame

local box = Instance.new("TextBox")
box.Size = UDim2.new(0.8, 0, 0, 40)
box.Position = UDim2.new(0.1, 0, 0, 50)
box.BackgroundColor3 = Color3.fromRGB(45, 45, 60)
box.TextColor3 = Color3.new(1, 1, 1)
box.PlaceholderText = "Speed (16-500)"
box.Text = "50"
box.TextScaled = true
box.Parent = frame

local button = Instance.new("TextButton")
button.Size = UDim2.new(0.8, 0, 0, 40)
button.Position = UDim2.new(0.1, 0, 0, 105)
button.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
button.Text = "APPLY SPEED"
button.TextColor3 = Color3.new(1, 1, 1)
button.TextScaled = true
button.Parent = frame

button.MouseButton1Click:Connect(function()
    local value = tonumber(box.Text)
    if value and value >= 0 and value <= 500 then
        speed = value
        local character = player.Character
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")
        if humanoid then
            humanoid.WalkSpeed = speed
        end
    end
end)

local function setup(character)
    local humanoid = character:WaitForChild("Humanoid")
    humanoid.WalkSpeed = speed
end

player.CharacterAdded:Connect(setup)

if player.Character then
    setup(player.Character)
end
