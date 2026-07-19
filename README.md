--[[
    ===========================================================================
    PROJECT     : VI - ACCESSORY MANAGER (ULTIMATE FIX)
    STYLE       : DYNAMIC NEON / GLASSMORPHISM
    FEATURES    : ACCESSORIES SELECTION LIST (SMART WELDING & INTERACTION FIX)
    ===========================================================================
]]

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local CoreGui = game:GetService("CoreGui")

local LocalPlayer = Players.LocalPlayer

-- ===========================================================================
-- [[ إعدادات الألوان والواجهة ]]
-- ===========================================================================

local ThemeColor = Color3.fromRGB(138, 43, 226) -- Purple
local UIColors = {
    Background = Color3.fromRGB(12, 12, 16),
    Header = Color3.fromRGB(18, 18, 22),
    Element = Color3.fromRGB(24, 24, 28),
    Text = Color3.fromRGB(240, 240, 240),
}

local TargetTable = {} 

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "VI_Accessory_Manager"
ScreenGui.Parent = (RunService:IsStudio() and LocalPlayer.PlayerGui) or CoreGui
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true

-- ===========================================================================
-- [[ الوظائف الأساسية للإكسسوارات ونظام اللحام الذكي ]]
-- ===========================================================================

local function PerfectEquip(itemName)
    local character = LocalPlayer.Character
    if not character then return false, "لا توجد شخصية (No Character)" end

    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if not humanoid then return false, "لم يتم العثور على Humanoid" end

    local targetItem = nil
    
    -- البحث في ReplicatedStorage عن العنصر
    for _, obj in pairs(ReplicatedStorage:GetDescendants()) do
        if obj.Name == itemName and (obj:IsA("Accessory") or obj:IsA("Model") or obj:IsA("Tool") or obj:IsA("BasePart")) then
            targetItem = obj
            break
        end
    end

    if not targetItem then return false, "لم يتم العثور على الإكسسوار في ملفات اللعبة" end

    -- حذف الإكسسوار القديم لمنع التكرار
    for _, child in ipairs(character:GetChildren()) do
        if child.Name == itemName then child:Destroy() end
    end
    for _, child in ipairs(LocalPlayer.Backpack:GetChildren()) do
        if child.Name == itemName then child:Destroy() end
    end

    -- استنساخ العنصر
    local clone = targetItem:Clone()
    clone.Name = itemName

    -- الاحتمال الأول: إذا كان أداة (Tool)
    if clone:IsA("Tool") then
        clone.Parent = LocalPlayer.Backpack
        humanoid:EquipTool(clone)
        return true, "تم تركيب الأداة"
    end

    -- الاحتمال الثاني: إذا كان إكسسوار رسمي من روبلوكس (Accessory)
    if clone:IsA("Accessory") then
        humanoid:AddAccessory(clone)
        return true, "تم تركيب الإكسسوار بالنظام الرسمي"
    end

    -- الاحتمال الثالث: إذا كان مجسم مخصص (Model أو BasePart)
    clone.Parent = character
    local handle = clone:IsA("BasePart") and clone or clone:FindFirstChild("Handle") or clone:FindFirstChildWhichIsA("BasePart") or clone.PrimaryPart
    
    if handle then
        -- 1. لحام الأجزاء الداخلية للمجسم بـ Handle أولاً (لمنع السقوط والاختفاء)
        if clone:IsA("Model") then
            for _, part in pairs(clone:GetDescendants()) do
                if part:IsA("BasePart") and part ~= handle then
                    local internalWeld = Instance.new("WeldConstraint")
                    internalWeld.Name = "VI_Internal_Weld"
                    internalWeld.Part0 = handle
                    internalWeld.Part1 = part
                    internalWeld.Parent = handle
                end
            end
        end

        -- 2. تحديد مكان اللحام الذكي بناءً على الاسم
        local lowerName = string.lower(itemName)
        local targetPart = character:FindFirstChild("UpperTorso") or character:FindFirstChild("Torso")
        local cframeOffset = CFrame.new(0, 0, 0)
        local cframeAngles = CFrame.Angles(0, 0, 0)
        
        if string.match(lowerName, "mask") or string.match(lowerName, "face") or string.match(lowerName, "blindfold") or string.match(lowerName, "eye") or string.match(lowerName, "glasses") then
            targetPart = character:FindFirstChild("Head")
            cframeOffset = CFrame.new(0, 0, -0.6)
        elseif string.match(lowerName, "hat") or string.match(lowerName, "hair") or string.match(lowerName, "headband") or string.match(lowerName, "horn") or string.match(lowerName, "crown") then
            targetPart = character:FindFirstChild("Head")
            cframeOffset = CFrame.new(0, 0.6, 0)
        elseif string.match(lowerName, "cape") or string.match(lowerName, "back") or string.match(lowerName, "wheel") or string.match(lowerName, "ribcage") or string.match(lowerName, "gourd") or string.match(lowerName, "wings") then
            targetPart = character:FindFirstChild("UpperTorso") or character:FindFirstChild("Torso")
            cframeOffset = CFrame.new(0, 0, 1)
        elseif string.match(lowerName, "sash") or string.match(lowerName, "tail") or string.match(lowerName, "belt") then
            targetPart = character:FindFirstChild("LowerTorso") or character:FindFirstChild("Torso")
            cframeOffset = CFrame.new(0, -0.5, 1)
        elseif string.match(lowerName, "sword") or string.match(lowerName, "blade") or string.match(lowerName, "grimoire") or string.match(lowerName, "book") or string.match(lowerName, "note") then
            targetPart = character:FindFirstChild("RightHand") or character:FindFirstChild("Right Arm") or targetPart
            cframeOffset = CFrame.new(0, -1, 0)
            cframeAngles = CFrame.Angles(math.rad(90), 0, 0)
        end
        
        -- 3. اللحام بالشخصية باستخدام Weld وليس WeldConstraint لثبات أفضل مع الانيميشن
        if targetPart then
            local mainWeld = Instance.new("Weld")
            mainWeld.Name = "VI_HOEP_Weld"
            mainWeld.Part0 = targetPart
            mainWeld.Part1 = handle
            -- استخدام C0 للتحكم الدقيق في الإزاحة والدوران نسبة لقطعة اللاعب
            mainWeld.C0 = cframeOffset * cframeAngles
            mainWeld.Parent = handle
        end

        -- 4. إغلاق التصادم وإلغاء التجميد بأمان (بعد اكتمال اللحام)
        for _, part in pairs(clone:GetDescendants()) do
            if part:IsA("BasePart") then
                part.Anchored = false
                part.CanCollide = false
                part.Massless = true -- يمنع الإكسسوار من إثقال حركة اللاعب
            end
        end
        if clone:IsA("BasePart") then
            clone.Anchored = false
            clone.CanCollide = false
            clone.Massless = true
        end
    end

    -- إعادة تشغيل السكربتات لتفعيل التفاعلات
    for _, scr in pairs(clone:GetDescendants()) do
        if scr:IsA("LocalScript") then
            scr.Disabled = true
            task.delay(0.1, function()
                scr.Disabled = false
            end)
        end
    end

    return true, "تم التركيب بنجاح"
end

local function RemoveAllAccessories()
    local char = LocalPlayer.Character
    if not char then return end
    
    for _, child in ipairs(char:GetChildren()) do
        if child:IsA("Accessory") or 
           (child:IsA("Model") and child:FindFirstChildWhichIsA("BasePart", true)) or
           (child:IsA("BasePart") and child:FindFirstChild("VI_HOEP_Weld")) or
           child:IsA("Tool") then
            child:Destroy()
        end
    end
end

-- ===========================================================================
-- [[ الواجهة المرئية ]]
-- ===========================================================================

local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 450, 0, 350)
MainFrame.Position = UDim2.new(0.5, -225, 0.5, -175)
MainFrame.BackgroundColor3 = UIColors.Background
MainFrame.BorderSizePixel = 0
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 8)

local NeonStroke = Instance.new("UIStroke", MainFrame)
NeonStroke.Thickness = 2.5
NeonStroke.Color = ThemeColor

local Header = Instance.new("Frame", MainFrame)
Header.Size = UDim2.new(1, 0, 0, 35)
Header.BackgroundColor3 = UIColors.Header
Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 8)

local Title = Instance.new("TextLabel", Header)
Title.Size = UDim2.new(1, 0, 1, 0)
Title.BackgroundTransparency = 1
Title.Text = "VI - ACCESSORIES MANAGER"
Title.TextColor3 = ThemeColor
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.TextXAlignment = Enum.TextXAlignment.Center

-- نظام السحب
local dragging, dragInput, dragStart, startPos
Header.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true; dragStart = input.Position; startPos = MainFrame.Position
        input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then dragging = false end end)
    end
end)
Header.InputChanged:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseMovement then dragInput = input end end)
UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
    end
end)

-- ===========================================================================
-- [[ أيقونة الإخفاء والإظهار ]]
-- ===========================================================================

local ViBtn = Instance.new("TextButton", ScreenGui)
ViBtn.Name = "VI_Toggle"
ViBtn.Size = UDim2.new(0, 35, 0, 35)
ViBtn.Position = UDim2.new(0, 15, 0, 45) 
ViBtn.BackgroundColor3 = UIColors.Element
ViBtn.Text = "VI"
ViBtn.TextColor3 = ThemeColor
ViBtn.Font = Enum.Font.GothamBold
ViBtn.TextSize = 14
Instance.new("UICorner", ViBtn).CornerRadius = UDim.new(1, 0) 
Instance.new("UIStroke", ViBtn).Color = ThemeColor

local iconDragging, iconDragInput, iconDragStart, iconStartPos
ViBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        iconDragging = true; iconDragStart = input.Position; iconStartPos = ViBtn.Position
        input.Changed:Connect(function() if input.UserInputState == Enum.UserInputState.End then iconDragging = false end end)
    end
end)
ViBtn.InputChanged:Connect(function(input) if input.UserInputType == Enum.UserInputType.MouseMovement then iconDragInput = input end end)
UserInputService.InputChanged:Connect(function(input)
    if input == iconDragInput and iconDragging then
        local delta = input.Position - iconDragStart
        ViBtn.Position = UDim2.new(iconStartPos.X.Scale, iconStartPos.X.Offset + delta.X, iconStartPos.Y.Scale, iconStartPos.Y.Offset + delta.Y)
    end
end)

ViBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
end)

-- ===========================================================================
-- [[ بناء قائمة الإكسسوارات ]]
-- ===========================================================================

local ListContainer = Instance.new("Frame", MainFrame)
ListContainer.Size = UDim2.new(1, -20, 1, -50)
ListContainer.Position = UDim2.new(0, 10, 0, 40)
ListContainer.BackgroundTransparency = 1

local ScrollFrame = Instance.new("ScrollingFrame", ListContainer)
ScrollFrame.Size = UDim2.new(1, 0, 1, -40)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.ScrollBarThickness = 4
ScrollFrame.ScrollBarImageColor3 = ThemeColor

local ListLayout = Instance.new("UIListLayout", ScrollFrame)
ListLayout.Padding = UDim.new(0, 5)
ListLayout.SortOrder = Enum.SortOrder.Name

local ThemedBtns = {}

local RemoveAllBtn = Instance.new("TextButton", ListContainer)
RemoveAllBtn.Size = UDim2.new(0.5, -5, 0, 30)
RemoveAllBtn.Position = UDim2.new(0, 0, 1, -30)
RemoveAllBtn.BackgroundColor3 = Color3.fromRGB(80, 20, 20)
RemoveAllBtn.Text = "Remove All"
RemoveAllBtn.TextColor3 = Color3.fromRGB(255, 200, 200)
RemoveAllBtn.Font = Enum.Font.GothamBold
RemoveAllBtn.TextSize = 12
Instance.new("UICorner", RemoveAllBtn).CornerRadius = UDim.new(0, 6)

local RefreshBtn = Instance.new("TextButton", ListContainer)
RefreshBtn.Size = UDim2.new(0.5, -5, 0, 30)
RefreshBtn.Position = UDim2.new(0.5, 5, 1, -30)
RefreshBtn.BackgroundColor3 = UIColors.Element
RefreshBtn.Text = "Refresh List"
RefreshBtn.TextColor3 = UIColors.Text
RefreshBtn.Font = Enum.Font.GothamBold
RefreshBtn.TextSize = 12
Instance.new("UICorner", RefreshBtn).CornerRadius = UDim.new(0, 6)

local function RefreshList()
    for _, child in pairs(ScrollFrame:GetChildren()) do
        if child:IsA("TextButton") then child:Destroy() end
    end
    ThemedBtns = {}
    
    local found = {}
    local yOffset = 0
    
    local function add(name)
        if name and name ~= "" and not found[name] then
            if string.len(name) > 2 and not string.match(name, "Weld") and not string.match(name, "Script") then
                found[name] = true
                
                local btn = Instance.new("TextButton", ScrollFrame)
                btn.Name = name
                btn.Size = UDim2.new(1, -10, 0, 30)
                btn.BackgroundColor3 = TargetTable[name] and ThemeColor or UIColors.Element
                btn.Text = "  " .. name
                btn.TextColor3 = UIColors.Text
                btn.Font = Enum.Font.Gotham
                btn.TextSize = 12
                btn.TextXAlignment = Enum.TextXAlignment.Left
                Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)

                table.insert(ThemedBtns, {Btn = btn, Name = name})

                btn.MouseButton1Click:Connect(function()
                    TargetTable[name] = not TargetTable[name]
                    
                    if TargetTable[name] then
                        btn.BackgroundColor3 = ThemeColor
                        local success, msg = PerfectEquip(name)
                        if not success then
                            TargetTable[name] = false
                            btn.BackgroundColor3 = UIColors.Element
                            warn("[VI ACCESSORY]: Failed - " .. msg)
                        end
                    else
                        btn.BackgroundColor3 = UIColors.Element
                        local char = LocalPlayer.Character
                        if char then
                            for _, child in ipairs(char:GetChildren()) do
                                if child.Name == name then child:Destroy() end
                            end
                        end
                    end
                end)
                yOffset = yOffset + 35
            end
        end
    end

    for _, obj in pairs(ReplicatedStorage:GetDescendants()) do
        if obj:IsA("Accessory") or obj:IsA("Tool") or (obj:IsA("Model") and obj:FindFirstChildWhichIsA("BasePart", true)) or obj:IsA("BasePart") then
            add(obj.Name)
        elseif obj:IsA("StringValue") then
            local ln = string.lower(obj.Name)
            if string.find(ln, "ugc") or string.find(ln, "accessory") or string.find(ln, "item") then
                add(obj.Value)
            end
        end
    end
    
    local hardcoded = {
        "Itachi Headband", "Obito War Mask", "Hokage Hat", "Power's Horns", "Speed o' Sonic cape", "Susano'o Ribcage",
        "Gojo Bandage Blindfold", "Ichigo's Hollow Mask", "Garou sash", "Black Clover Grimoire", "Kisame's Samehada", "Saitama Cape",
        "Death Gattling cape", "Atomic Samurai cape", "Hokage cape", "Gaara Gourd", "Sukuna facemasks", "Pain Chakra Receiver",
        "Garou's Bandages", "Saitama's Shoes", "Angle Chain", "Goku tail", "Death Note", "Mahoraga wheel"
    }
    for _, v in ipairs(hardcoded) do add(v) end
    
    ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, yOffset)
end

RemoveAllBtn.MouseButton1Click:Connect(function()
    for k in pairs(TargetTable) do TargetTable[k] = false end
    for _, item in pairs(ThemedBtns) do if item.Btn then item.Btn.BackgroundColor3 = UIColors.Element end end
    RemoveAllAccessories()
end)

RefreshBtn.MouseButton1Click:Connect(function()
    RefreshList()
end)

RefreshList()

-- إخفاء/إظهار عبر الكيبورد (RightShift)
UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.RightShift then
        MainFrame.Visible = not MainFrame.Visible
    end
end)
