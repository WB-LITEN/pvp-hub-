--[[
    LITEN'S HUB - VERSÃO 3.3 (PORTUGUÊS) - TEAM CHECK CORRIGIDO
    - Usa Team e TeamColor para detecção de times
    - Funciona em jogos que usam leaderstats ou valores personalizados? (opcional)
    - ESP: caixa, linha, barra de vida acima da cabeça
    - Aimbot (FOV, suavidade, força, mira na cabeça)
    - Triggerbot, No Recoil (opcional), etc.
    - Mouse livre ao abrir hub (RightShift)
    - TODAS AS FUNÇÕES INICIAM DESLIGADAS
]]

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local GuiService = game:GetService("GuiService")
local Camera = workspace.CurrentCamera
local VirtualInput = game:GetService("VirtualInputManager")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local Mouse = player:GetMouse()

-- ========== CONFIGURAÇÕES (TUDO OFF) ==========
local espBoxEnabled = false
local espLineEnabled = false
local espHealthBarEnabled = false
local aimbotEnabled = false
local teamCheckEnabled = true
local triggerbotEnabled = false
local triggerbotKey = Enum.KeyCode.LeftAlt
local triggerbotDelay = 0.05

local aimFOV = 200
local aimSmooth = 0.3
local aimStrength = 0.6
local aimbotToggleKey = Enum.KeyCode.LeftControl

-- Cores
local espBoxColor = Color3.fromRGB(46, 139, 87)
local espLineColor = Color3.fromRGB(214, 229, 220)
local healthColorGood = Color3.fromRGB(46, 204, 113)
local healthColorBad = Color3.fromRGB(231, 76, 60)

local drawingObjects = {}
local lastTriggerShot = 0

-- ========== FUNÇÃO DE TEAM CHECK ROBUSTA ==========
-- Tenta diferentes métodos para identificar o time do jogador
local function getPlayerTeam(plr)
    -- Método 1: Team padrão do Roblox
    if plr.Team then
        return plr.Team
    end
    -- Método 2: TeamColor (muito comum em jogos de tiro)
    if plr.TeamColor then
        return plr.TeamColor
    end
    -- Método 3: leaderstats (ex: "Team" ou "Time" no leaderstats)
    local leaderstats = plr:FindFirstChild("leaderstats")
    if leaderstats then
        local teamStat = leaderstats:FindFirstChild("Team") or leaderstats:FindFirstChild("Time") or leaderstats:FindFirstChild("Clan")
        if teamStat and teamStat.Value then
            return teamStat.Value
        end
    end
    -- Se não conseguir, retorna nil (será considerado inimigo)
    return nil
end

-- Verifica se dois jogadores são do mesmo time
local function isSameTeam(plr1, plr2)
    local team1 = getPlayerTeam(plr1)
    local team2 = getPlayerTeam(plr2)
    if team1 == nil or team2 == nil then return false end -- times desconhecidos são tratados como inimigos
    if type(team1) == "Color3" and type(team2) == "Color3" then
        return team1 == team2
    end
    return team1 == team2
end

-- Função isEnemy corrigida
local function isEnemy(plr)
    if plr == player then return false end
    if not teamCheckEnabled then return true end
    return not isSameTeam(player, plr)
end

-- Verifica se o jogador está vivo e jogando (não espectador)
local function isAliveAndPlaying(plr)
    local char = plr.Character
    if not char then return false end
    local humanoid = char:FindFirstChild("Humanoid")
    if not humanoid or humanoid.Health <= 0 then return false end
    if not char:FindFirstChild("HumanoidRootPart") then return false end
    return true
end

-- Função combinada: alvo válido (inimigo vivo)
local function isValidTarget(plr)
    return isEnemy(plr) and isAliveAndPlaying(plr)
end

-- Controle do mouse
local function setMouseLock(locked)
    if locked then
        UserInputService.MouseBehavior = Enum.MouseBehavior.LockCenter
        UserInputService.MouseIconEnabled = false
    else
        UserInputService.MouseBehavior = Enum.MouseBehavior.Default
        UserInputService.MouseIconEnabled = true
    end
end

-- ========== TEMA E GUI (mesma estrutura das versões anteriores) ==========
local THEME = {
    BG = Color3.fromRGB(11, 15, 12),
    PANEL = Color3.fromRGB(18, 26, 20),
    PANEL_2 = Color3.fromRGB(22, 32, 25),
    STROKE = Color3.fromRGB(46, 139, 87),
    STROKE_DARK = Color3.fromRGB(31, 95, 63),
    TEXT = Color3.fromRGB(214, 229, 220),
    SUBTEXT = Color3.fromRGB(138, 170, 150),
    BUTTON = Color3.fromRGB(24, 36, 28),
    BUTTON_HOVER = Color3.fromRGB(34, 50, 39),
    ACTIVE = Color3.fromRGB(46, 139, 87),
    ACTIVE_2 = Color3.fromRGB(63, 163, 108),
    CLOSE = Color3.fromRGB(120, 45, 45),
    CLOSE_HOVER = Color3.fromRGB(150, 60, 60),
    SHADOW = Color3.fromRGB(0, 0, 0),
}

local SETTINGS = {
    Blur = true,
    SmoothAnimations = true,
    SystemNotifications = true,
}

local function getTweenInfo(defaultTime)
    local t = SETTINGS.SmoothAnimations and defaultTime or 0.01
    return TweenInfo.new(t, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
end

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "LITENS_HUB"
gui.ResetOnSpawn = false
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.IgnoreGuiInset = true
gui.Parent = playerGui

local blurHolder = Instance.new("Frame")
blurHolder.Name = "BlurHolder"
blurHolder.Size = UDim2.fromScale(1, 1)
blurHolder.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
blurHolder.BackgroundTransparency = 0.35
blurHolder.BorderSizePixel = 0
blurHolder.Visible = true
blurHolder.Parent = gui

local notificationsHolder = Instance.new("Frame")
notificationsHolder.Name = "Notifications"
notificationsHolder.BackgroundTransparency = 1
notificationsHolder.AnchorPoint = Vector2.new(1, 0)
notificationsHolder.Position = UDim2.new(1, -20, 0, 20)
notificationsHolder.Size = UDim2.fromOffset(260, 180)
notificationsHolder.Parent = gui

local notifLayout = Instance.new("UIListLayout")
notifLayout.Padding = UDim.new(0, 8)
notifLayout.HorizontalAlignment = Enum.HorizontalAlignment.Right
notifLayout.VerticalAlignment = Enum.VerticalAlignment.Top
notifLayout.Parent = notificationsHolder

local function notify(message)
    if not SETTINGS.SystemNotifications then return end
    local card = Instance.new("Frame")
    card.BackgroundColor3 = THEME.PANEL
    card.BackgroundTransparency = 0.08
    card.Size = UDim2.fromOffset(250, 42)
    card.BorderSizePixel = 0
    card.Parent = notificationsHolder
    local cardCorner = Instance.new("UICorner")
    cardCorner.CornerRadius = UDim.new(0, 10)
    cardCorner.Parent = card
    local cardStroke = Instance.new("UIStroke")
    cardStroke.Color = THEME.STROKE
    cardStroke.Transparency = 0.18
    cardStroke.Parent = card
    local dot = Instance.new("Frame")
    dot.Size = UDim2.fromOffset(10, 10)
    dot.Position = UDim2.new(0, 12, 0.5, -5)
    dot.BackgroundColor3 = THEME.ACTIVE
    dot.BorderSizePixel = 0
    dot.Parent = card
    local dotCorner = Instance.new("UICorner")
    dotCorner.CornerRadius = UDim.new(1, 0)
    dotCorner.Parent = dot
    local label = Instance.new("TextLabel")
    label.BackgroundTransparency = 1
    label.Position = UDim2.new(0, 30, 0, 0)
    label.Size = UDim2.new(1, -40, 1, 0)
    label.Font = Enum.Font.Code
    label.Text = message
    label.TextColor3 = THEME.TEXT
    label.TextSize = 14
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = card
    task.delay(2.2, function()
        if card and card.Parent then
            local tween = TweenService:Create(card, getTweenInfo(0.18), { BackgroundTransparency = 1 })
            tween:Play()
            tween.Completed:Connect(function() if card then card:Destroy() end end)
        end
    end)
end

local main = Instance.new("Frame")
main.Name = "Main"
main.AnchorPoint = Vector2.new(0.5, 0.5)
main.Position = UDim2.fromScale(0.5, 0.5)
main.Size = UDim2.fromOffset(820, 500)
main.BackgroundColor3 = THEME.BG
main.BorderSizePixel = 0
main.ClipsDescendants = true
main.Parent = gui

local mainCorner = Instance.new("UICorner")
mainCorner.CornerRadius = UDim.new(0, 14)
mainCorner.Parent = main
local mainStroke = Instance.new("UIStroke")
mainStroke.Color = THEME.STROKE
mainStroke.Thickness = 1.5
mainStroke.Transparency = 0.15
mainStroke.Parent = main
local shadow = Instance.new("ImageLabel")
shadow.Name = "Shadow"
shadow.AnchorPoint = Vector2.new(0.5, 0.5)
shadow.Position = UDim2.fromScale(0.5, 0.5)
shadow.Size = UDim2.new(1, 45, 1, 45)
shadow.BackgroundTransparency = 1
shadow.Image = "rbxassetid://1316045217"
shadow.ImageColor3 = THEME.SHADOW
shadow.ImageTransparency = 0.35
shadow.ScaleType = Enum.ScaleType.Slice
shadow.SliceCenter = Rect.new(10, 10, 118, 118)
shadow.ZIndex = 0
shadow.Parent = main
main.ZIndex = 2

local topBar = Instance.new("Frame")
topBar.Name = "TopBar"
topBar.Size = UDim2.new(1, 0, 0, 54)
topBar.BackgroundColor3 = THEME.PANEL
topBar.BorderSizePixel = 0
topBar.Parent = main
local topCorner = Instance.new("UICorner")
topCorner.CornerRadius = UDim.new(0, 14)
topCorner.Parent = topBar
local topFix = Instance.new("Frame")
topFix.Size = UDim2.new(1, 0, 0, 20)
topFix.Position = UDim2.new(0, 0, 1, -20)
topFix.BackgroundColor3 = THEME.PANEL
topFix.BorderSizePixel = 0
topFix.Parent = topBar
local title = Instance.new("TextLabel")
title.Name = "Title"
title.BackgroundTransparency = 1
title.Position = UDim2.new(0, 20, 0, 6)
title.Size = UDim2.new(0, 350, 0, 24)
title.Font = Enum.Font.Code
title.Text = "LITEN'S HUB"
title.TextColor3 = THEME.TEXT
title.TextSize = 23
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = topBar
local subTitle = Instance.new("TextLabel")
subTitle.BackgroundTransparency = 1
subTitle.Position = UDim2.new(0, 20, 0, 28)
subTitle.Size = UDim2.new(0, 450, 0, 18)
subTitle.Font = Enum.Font.Code
subTitle.Text = "INTERFACE FOREST // TEAM CHECK ROBUSTO"
subTitle.TextColor3 = THEME.SUBTEXT
subTitle.TextSize = 13
subTitle.TextXAlignment = Enum.TextXAlignment.Left
subTitle.Parent = topBar
local line = Instance.new("Frame")
line.Size = UDim2.new(1, 0, 0, 1)
line.Position = UDim2.new(0, 0, 1, -1)
line.BackgroundColor3 = THEME.STROKE
line.BorderSizePixel = 0
line.Parent = topBar
local closeButton = Instance.new("TextButton")
closeButton.Name = "CloseButton"
closeButton.AnchorPoint = Vector2.new(1, 0.5)
closeButton.Position = UDim2.new(1, -16, 0.5, 0)
closeButton.Size = UDim2.fromOffset(42, 32)
closeButton.BackgroundColor3 = THEME.CLOSE
closeButton.Text = "X"
closeButton.TextColor3 = Color3.fromRGB(255, 255, 255)
closeButton.Font = Enum.Font.Code
closeButton.TextSize = 22
closeButton.AutoButtonColor = false
closeButton.Parent = topBar
local closeCorner = Instance.new("UICorner")
closeCorner.CornerRadius = UDim.new(0, 8)
closeCorner.Parent = closeButton
local closeStroke = Instance.new("UIStroke")
closeStroke.Color = Color3.fromRGB(180, 90, 90)
closeStroke.Transparency = 0.15
closeStroke.Parent = closeButton

local sideBar = Instance.new("Frame")
sideBar.Name = "Sidebar"
sideBar.Position = UDim2.new(0, 0, 0, 54)
sideBar.Size = UDim2.new(0, 180, 1, -54)
sideBar.BackgroundColor3 = THEME.PANEL_2
sideBar.BorderSizePixel = 0
sideBar.Parent = main
local sideFix = Instance.new("Frame")
sideFix.Size = UDim2.new(0, 14, 1, 0)
sideFix.Position = UDim2.new(1, -14, 0, 0)
sideFix.BackgroundColor3 = THEME.PANEL_2
sideFix.BorderSizePixel = 0
sideFix.Parent = sideBar
local sideLine = Instance.new("Frame")
sideLine.Size = UDim2.new(0, 1, 1, 0)
sideLine.Position = UDim2.new(1, -1, 0, 0)
sideLine.BackgroundColor3 = THEME.STROKE_DARK
sideLine.BorderSizePixel = 0
sideLine.Parent = sideBar
local navTitle = Instance.new("TextLabel")
navTitle.BackgroundTransparency = 1
navTitle.Position = UDim2.new(0, 16, 0, 12)
navTitle.Size = UDim2.new(1, -32, 0, 22)
navTitle.Text = "NAVEGAÇÃO"
navTitle.Font = Enum.Font.Code
navTitle.TextSize = 16
navTitle.TextColor3 = THEME.SUBTEXT
navTitle.TextXAlignment = Enum.TextXAlignment.Left
navTitle.Parent = sideBar
local navContainer = Instance.new("Frame")
navContainer.BackgroundTransparency = 1
navContainer.Position = UDim2.new(0, 12, 0, 46)
navContainer.Size = UDim2.new(1, -24, 0, 220)
navContainer.Parent = sideBar
local navLayout = Instance.new("UIListLayout")
navLayout.Padding = UDim.new(0, 10)
navLayout.FillDirection = Enum.FillDirection.Vertical
navLayout.SortOrder = Enum.SortOrder.LayoutOrder
navLayout.Parent = navContainer

local content = Instance.new("Frame")
content.Name = "Content"
content.BackgroundTransparency = 1
content.Position = UDim2.new(0, 195, 0, 68)
content.Size = UDim2.new(1, -210, 1, -82)
content.ClipsDescendants = true
content.Parent = main

local bottomInfo = Instance.new("TextLabel")
bottomInfo.BackgroundTransparency = 1
bottomInfo.AnchorPoint = Vector2.new(0, 1)
bottomInfo.Position = UDim2.new(0, 16, 1, -12)
bottomInfo.Size = UDim2.new(1, -32, 0, 18)
bottomInfo.Text = "APERTE RIGHTSHIFT PARA ABRIR/FECHAR"
bottomInfo.Font = Enum.Font.Code
bottomInfo.TextSize = 12
bottomInfo.TextColor3 = THEME.SUBTEXT
bottomInfo.TextXAlignment = Enum.TextXAlignment.Left
bottomInfo.Parent = main

-- Arrastar
local dragArea = topBar
local dragging = false
local dragStart, startPos
local function clampMainPosition(pos)
    local viewport = workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize or Vector2.new(1920, 1080)
    local inset = GuiService:GetGuiInset()
    local mainWidth = main.AbsoluteSize.X
    local mainHeight = main.AbsoluteSize.Y
    local halfW = math.floor(mainWidth / 2)
    local halfH = math.floor(mainHeight / 2)
    local minX = halfW
    local maxX = viewport.X - halfW
    local minY = inset.Y + halfH
    local maxY = viewport.Y - halfH
    local x = math.clamp(pos.X.Offset, minX, maxX)
    local y = math.clamp(pos.Y.Offset, minY, maxY)
    return UDim2.new(0, x, 0, y)
end
dragArea.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = main.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then dragging = false end
        end)
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStart
        local target = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        main.Position = clampMainPosition(target)
    end
end)

-- Funções de construção da GUI (makePage, makeSection, makeInfoLabel, makeToggle) - iguais às anteriores
local function makePage(name)
    local page = Instance.new("Frame")
    page.Name = name
    page.Size = UDim2.fromScale(1, 1)
    page.BackgroundTransparency = 1
    page.Visible = false
    page.Parent = content
    return page
end

local function makeSection(parent, titleText, pos, size)
    local section = Instance.new("Frame")
    section.BackgroundColor3 = THEME.PANEL
    section.BorderSizePixel = 0
    section.Position = pos
    section.Size = size
    section.Parent = parent
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 12)
    corner.Parent = section
    local stroke = Instance.new("UIStroke")
    stroke.Color = THEME.STROKE_DARK
    stroke.Transparency = 0.15
    stroke.Parent = section
    local titleLabel = Instance.new("TextLabel")
    titleLabel.BackgroundTransparency = 1
    titleLabel.Position = UDim2.new(0, 14, 0, 10)
    titleLabel.Size = UDim2.new(1, -28, 0, 22)
    titleLabel.Font = Enum.Font.Code
    titleLabel.Text = titleText
    titleLabel.TextColor3 = THEME.TEXT
    titleLabel.TextSize = 17
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.Parent = section
    local line2 = Instance.new("Frame")
    line2.BackgroundColor3 = THEME.STROKE_DARK
    line2.BorderSizePixel = 0
    line2.Position = UDim2.new(0, 14, 0, 38)
    line2.Size = UDim2.new(1, -28, 0, 1)
    line2.Parent = section
    return section
end

local function makeInfoLabel(parent, text, y)
    local lbl = Instance.new("TextLabel")
    lbl.BackgroundTransparency = 1
    lbl.Position = UDim2.new(0, 16, 0, y)
    lbl.Size = UDim2.new(1, -32, 0, 24)
    lbl.Font = Enum.Font.Code
    lbl.Text = text
    lbl.TextColor3 = THEME.SUBTEXT
    lbl.TextSize = 15
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Parent = parent
    return lbl
end

local function makeToggle(parent, text, pos, defaultState, onChanged)
    local holder = Instance.new("Frame")
    holder.BackgroundColor3 = THEME.PANEL_2
    holder.BorderSizePixel = 0
    holder.Position = pos
    holder.Size = UDim2.new(1, -24, 0, 52)
    holder.Parent = parent
    local holderCorner = Instance.new("UICorner")
    holderCorner.CornerRadius = UDim.new(0, 10)
    holderCorner.Parent = holder
    local holderStroke = Instance.new("UIStroke")
    holderStroke.Color = THEME.STROKE_DARK
    holderStroke.Transparency = 0.2
    holderStroke.Parent = holder
    local label = Instance.new("TextLabel")
    label.BackgroundTransparency = 1
    label.Position = UDim2.new(0, 14, 0, 0)
    label.Size = UDim2.new(1, -110, 1, 0)
    label.Font = Enum.Font.Code
    label.Text = text
    label.TextColor3 = THEME.TEXT
    label.TextSize = 16
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.Parent = holder
    local toggleBtn = Instance.new("TextButton")
    toggleBtn.AnchorPoint = Vector2.new(1, 0.5)
    toggleBtn.Position = UDim2.new(1, -14, 0.5, 0)
    toggleBtn.Size = UDim2.fromOffset(74, 30)
    toggleBtn.BackgroundColor3 = THEME.BUTTON
    toggleBtn.Text = "OFF"
    toggleBtn.TextColor3 = THEME.SUBTEXT
    toggleBtn.Font = Enum.Font.Code
    toggleBtn.TextSize = 15
    toggleBtn.AutoButtonColor = false
    toggleBtn.Parent = holder
    local toggleCorner = Instance.new("UICorner")
    toggleCorner.CornerRadius = UDim.new(1, 0)
    toggleCorner.Parent = toggleBtn
    local knob = Instance.new("Frame")
    knob.Size = UDim2.fromOffset(24, 24)
    knob.Position = UDim2.new(0, 3, 0.5, -12)
    knob.BackgroundColor3 = THEME.TEXT
    knob.BorderSizePixel = 0
    knob.Parent = toggleBtn
    local knobCorner = Instance.new("UICorner")
    knobCorner.CornerRadius = UDim.new(1, 0)
    knobCorner.Parent = knob
    local state = defaultState == true
    local function update(animated)
        local tweenInfo = getTweenInfo(0.22)
        if state then
            if animated then
                TweenService:Create(toggleBtn, tweenInfo, { BackgroundColor3 = THEME.ACTIVE, TextColor3 = Color3.fromRGB(255,255,255) }):Play()
                TweenService:Create(knob, tweenInfo, { Position = UDim2.new(1, -27, 0.5, -12) }):Play()
            else
                toggleBtn.BackgroundColor3 = THEME.ACTIVE
                toggleBtn.TextColor3 = Color3.fromRGB(255,255,255)
                knob.Position = UDim2.new(1, -27, 0.5, -12)
            end
            toggleBtn.Text = "ON"
        else
            if animated then
                TweenService:Create(toggleBtn, tweenInfo, { BackgroundColor3 = THEME.BUTTON, TextColor3 = THEME.SUBTEXT }):Play()
                TweenService:Create(knob, tweenInfo, { Position = UDim2.new(0, 3, 0.5, -12) }):Play()
            else
                toggleBtn.BackgroundColor3 = THEME.BUTTON
                toggleBtn.TextColor3 = THEME.SUBTEXT
                knob.Position = UDim2.new(0, 3, 0.5, -12)
            end
            toggleBtn.Text = "OFF"
        end
    end
    toggleBtn.MouseButton1Click:Connect(function()
        state = not state
        update(true)
        if onChanged then onChanged(state) end
    end)
    toggleBtn.MouseEnter:Connect(function()
        if not state then TweenService:Create(toggleBtn, getTweenInfo(0.15), { BackgroundColor3 = THEME.BUTTON_HOVER }):Play() end
    end)
    toggleBtn.MouseLeave:Connect(function()
        if not state then TweenService:Create(toggleBtn, getTweenInfo(0.15), { BackgroundColor3 = THEME.BUTTON }):Play() end
    end)
    update(false)
    return holder
end

-- Páginas
local homePage = makePage("HOME")
local scriptsPage = makePage("SCRIPTS")
local settingsPage = makePage("SETTINGS")
local consolePage = makePage("CONSOLE")

-- HOME (conteúdo igual ao anterior, apenas atualizado texto)
do
    local left = makeSection(homePage, "BEM-VINDO", UDim2.new(0, 0, 0, 0), UDim2.new(0.52, -6, 1, 0))
    local right = makeSection(homePage, "STATUS", UDim2.new(0.52, 6, 0, 0), UDim2.new(0.48, -6, 1, 0))
    local welcome = Instance.new("TextLabel")
    welcome.BackgroundTransparency = 1
    welcome.Position = UDim2.new(0, 16, 0, 52)
    welcome.Size = UDim2.new(1, -32, 0, 34)
    welcome.Font = Enum.Font.Code
    welcome.Text = "BEM-VINDO DE VOLTA, LITEN"
    welcome.TextColor3 = THEME.TEXT
    welcome.TextSize = 24
    welcome.TextXAlignment = Enum.TextXAlignment.Left
    welcome.Parent = left
    makeInfoLabel(left, "USUÁRIO: "..player.Name, 98)
    makeInfoLabel(left, "ID: "..player.UserId, 126)
    makeInfoLabel(left, "SESSÃO: ATIVA", 154)
    makeInfoLabel(left, "STATUS HACK: TUDO OFF", 182)
    makeInfoLabel(left, "APERTE RIGHTSHIFT PARA ABRIR/FECHAR", 210)
    local avatar = Instance.new("ImageLabel")
    avatar.BackgroundColor3 = THEME.PANEL_2
    avatar.Position = UDim2.new(0, 16, 0, 260)
    avatar.Size = UDim2.fromOffset(110, 110)
    avatar.BorderSizePixel = 0
    avatar.Parent = left
    local avatarCorner = Instance.new("UICorner")
    avatarCorner.CornerRadius = UDim.new(0, 12)
    avatarCorner.Parent = avatar
    local avatarStroke = Instance.new("UIStroke")
    avatarStroke.Color = THEME.STROKE
    avatarStroke.Transparency = 0.15
    avatarStroke.Parent = avatar
    local thumb = Players:GetUserThumbnailAsync(player.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size180x180)
    avatar.Image = thumb
    local avatarText = Instance.new("TextLabel")
    avatarText.BackgroundTransparency = 1
    avatarText.Position = UDim2.new(0, 140, 0, 280)
    avatarText.Size = UDim2.new(1, -156, 0, 80)
    avatarText.Font = Enum.Font.Code
    avatarText.Text = "LITEN'S HUB 3.3\nTEAM CHECK ROBUSTO\nSUPORTA Team, TeamColor e leaderstats"
    avatarText.TextColor3 = THEME.SUBTEXT
    avatarText.TextSize = 15
    avatarText.TextXAlignment = Enum.TextXAlignment.Left
    avatarText.TextYAlignment = Enum.TextYAlignment.Top
    avatarText.Parent = left
    makeInfoLabel(right, "STATUS: ONLINE", 58)
    makeInfoLabel(right, "NÓ: ATIVO", 86)
    makeInfoLabel(right, "SISTEMA: ESTÁVEL", 114)
    makeInfoLabel(right, "TEMA: FOREST", 142)
    makeInfoLabel(right, "BUILD: 3.3", 170)
    local clockLabel = makeInfoLabel(right, "HORA DO SERVIDOR: 00:00:00", 210)
    RunService.RenderStepped:Connect(function() clockLabel.Text = "HORA DO SERVIDOR: "..os.date("%H:%M:%S") end)
    local terminal = Instance.new("TextLabel")
    terminal.BackgroundColor3 = THEME.PANEL_2
    terminal.Position = UDim2.new(0, 16, 0, 255)
    terminal.Size = UDim2.new(1, -32, 0, 140)
    terminal.BorderSizePixel = 0
    terminal.Font = Enum.Font.Code
    terminal.Text = "> forest_core 3.3 carregado\n> team check: ROBUSTO (Team/TeamColor/leaderstats)\n> filtro de mortos: ATIVO\n> tecla aimbot: " .. tostring(aimbotToggleKey):gsub("Enum.KeyCode.", "") .. "\n> tecla trigger: " .. tostring(triggerbotKey):gsub("Enum.KeyCode.", "") .. "\n> aguardando..."
    terminal.TextColor3 = THEME.ACTIVE_2
    terminal.TextSize = 15
    terminal.TextXAlignment = Enum.TextXAlignment.Left
    terminal.TextYAlignment = Enum.TextYAlignment.Top
    terminal.Parent = right
    local termCorner = Instance.new("UICorner")
    termCorner.CornerRadius = UDim.new(0, 10)
    termCorner.Parent = terminal
    local termStroke = Instance.new("UIStroke")
    termStroke.Color = THEME.STROKE_DARK
    termStroke.Transparency = 0.2
    termStroke.Parent = terminal
end

-- Página SCRIPTS (igual à versão anterior, mas com team check mais confiável)
do
    local leftSection = makeSection(scriptsPage, "HACKS DE TIRO", UDim2.new(0, 0, 0, 0), UDim2.new(0.52, -6, 1, 0))
    local rightSection = makeSection(scriptsPage, "AJUSTES FINOS", UDim2.new(0.52, 6, 0, 0), UDim2.new(0.48, -6, 1, 0))

    makeToggle(leftSection, "ESP: CAIXA", UDim2.new(0, 12, 0, 56), espBoxEnabled, function(state)
        espBoxEnabled = state
        notify("CAIXA ESP: " .. (state and "LIGADO" or "DESLIGADO"))
    end)
    makeToggle(leftSection, "ESP: LINHA", UDim2.new(0, 12, 0, 118), espLineEnabled, function(state)
        espLineEnabled = state
        notify("LINHA ESP: " .. (state and "LIGADO" or "DESLIGADO"))
    end)
    makeToggle(leftSection, "ESP: BARRA DE VIDA (ACIMA)", UDim2.new(0, 12, 0, 180), espHealthBarEnabled, function(state)
        espHealthBarEnabled = state
        notify("BARRA DE VIDA: " .. (state and "LIGADO" or "DESLIGADO"))
    end)
    makeToggle(leftSection, "AIMBOT (ATIVO)", UDim2.new(0, 12, 0, 242), aimbotEnabled, function(state)
        aimbotEnabled = state
        notify("AIMBOT: " .. (state and "LIGADO" or "DESLIGADO"))
        local homeLeft = homePage:FindFirstChild("BEM-VINDO") and homePage:FindFirstChild("BEM-VINDO").Parent
        if homeLeft then
            for _, lbl in pairs(homeLeft:GetDescendants()) do
                if lbl:IsA("TextLabel") and lbl.Text:find("STATUS HACK") then
                    lbl.Text = "STATUS HACK: " .. (state and "AIMBOT ON" or "TUDO OFF")
                end
            end
        end
    end)
    makeToggle(leftSection, "TEAM CHECK (SÓ INIMIGOS)", UDim2.new(0, 12, 0, 304), teamCheckEnabled, function(state)
        teamCheckEnabled = state
        notify("TEAM CHECK: " .. (state and "APENAS INIMIGOS" or "TODOS JOGADORES"))
        local term = homePage:FindFirstChild("STATUS") and homePage:FindFirstChild("STATUS"):FindFirstChildWhichIsA("TextLabel")
        if term and term.Text:find("team check") then
            term.Text = "> forest_core 3.3 carregado\n> team check: " .. (state and "ROBUSTO" or "DESATIVADO") .. "\n> filtro de mortos: ATIVO\n> tecla aimbot: " .. tostring(aimbotToggleKey):gsub("Enum.KeyCode.", "") .. "\n> tecla trigger: " .. tostring(triggerbotKey):gsub("Enum.KeyCode.", "") .. "\n> aguardando..."
        end
    end)
    makeToggle(leftSection, "TRIGGERBOT (TIRO AUTO)", UDim2.new(0, 12, 0, 366), triggerbotEnabled, function(state)
        triggerbotEnabled = state
        notify("TRIGGERBOT: " .. (state and "LIGADO" or "DESLIGADO"))
    end)

    -- Sliders
    local fovLabel = makeInfoLabel(rightSection, "FOV AIMBOT: " .. aimFOV .. " px", 58)
    local btnMinusF = Instance.new("TextButton")
    btnMinusF.Size = UDim2.fromOffset(30, 24); btnMinusF.Position = UDim2.new(0, 16, 0, 82); btnMinusF.Text = "-"; btnMinusF.BackgroundColor3 = THEME.BUTTON; btnMinusF.TextColor3 = THEME.TEXT; btnMinusF.Parent = rightSection
    local btnPlusF = Instance.new("TextButton")
    btnPlusF.Size = UDim2.fromOffset(30, 24); btnPlusF.Position = UDim2.new(0, 56, 0, 82); btnPlusF.Text = "+"; btnPlusF.BackgroundColor3 = THEME.BUTTON; btnPlusF.TextColor3 = THEME.TEXT; btnPlusF.Parent = rightSection
    btnMinusF.MouseButton1Click:Connect(function() aimFOV = math.max(50, aimFOV - 10); fovLabel.Text = "FOV AIMBOT: " .. aimFOV .. " px" end)
    btnPlusF.MouseButton1Click:Connect(function() aimFOV = math.min(500, aimFOV + 10); fovLabel.Text = "FOV AIMBOT: " .. aimFOV .. " px" end)

    local smoothLabel = makeInfoLabel(rightSection, "SUAVIDADE: " .. string.format("%.2f", aimSmooth), 130)
    local btnMinusS = Instance.new("TextButton"); btnMinusS.Size = UDim2.fromOffset(30, 24); btnMinusS.Position = UDim2.new(0, 16, 0, 154); btnMinusS.Text = "-"; btnMinusS.BackgroundColor3 = THEME.BUTTON; btnMinusS.Parent = rightSection
    local btnPlusS = Instance.new("TextButton"); btnPlusS.Size = UDim2.fromOffset(30, 24); btnPlusS.Position = UDim2.new(0, 56, 0, 154); btnPlusS.Text = "+"; btnPlusS.BackgroundColor3 = THEME.BUTTON; btnPlusS.Parent = rightSection
    btnMinusS.MouseButton1Click:Connect(function() aimSmooth = math.max(0, aimSmooth - 0.05); smoothLabel.Text = "SUAVIDADE: " .. string.format("%.2f", aimSmooth) end)
    btnPlusS.MouseButton1Click:Connect(function() aimSmooth = math.min(0.95, aimSmooth + 0.05); smoothLabel.Text = "SUAVIDADE: " .. string.format("%.2f", aimSmooth) end)

    local strengthLabel = makeInfoLabel(rightSection, "FORÇA (PUXADA): " .. string.format("%.2f", aimStrength), 202)
    local btnMinusStr = Instance.new("TextButton"); btnMinusStr.Size = UDim2.fromOffset(30, 24); btnMinusStr.Position = UDim2.new(0, 16, 0, 226); btnMinusStr.Text = "-"; btnMinusStr.BackgroundColor3 = THEME.BUTTON; btnMinusStr.Parent = rightSection
    local btnPlusStr = Instance.new("TextButton"); btnPlusStr.Size = UDim2.fromOffset(30, 24); btnPlusStr.Position = UDim2.new(0, 56, 0, 226); btnPlusStr.Text = "+"; btnPlusStr.BackgroundColor3 = THEME.BUTTON; btnPlusStr.Parent = rightSection
    btnMinusStr.MouseButton1Click:Connect(function() aimStrength = math.max(0.1, aimStrength - 0.05); strengthLabel.Text = "FORÇA (PUXADA): " .. string.format("%.2f", aimStrength) end)
    btnPlusStr.MouseButton1Click:Connect(function() aimStrength = math.min(1.0, aimStrength + 0.05); strengthLabel.Text = "FORÇA (PUXADA): " .. string.format("%.2f", aimStrength) end)

    local delayLabel = makeInfoLabel(rightSection, "DELAY TRIGGER: " .. string.format("%.0f", triggerbotDelay * 1000) .. " ms", 274)
    local btnMinusD = Instance.new("TextButton"); btnMinusD.Size = UDim2.fromOffset(30, 24); btnMinusD.Position = UDim2.new(0, 16, 0, 298); btnMinusD.Text = "-"; btnMinusD.BackgroundColor3 = THEME.BUTTON; btnMinusD.Parent = rightSection
    local btnPlusD = Instance.new("TextButton"); btnPlusD.Size = UDim2.fromOffset(30, 24); btnPlusD.Position = UDim2.new(0, 56, 0, 298); btnPlusD.Text = "+"; btnPlusD.BackgroundColor3 = THEME.BUTTON; btnPlusD.Parent = rightSection
    btnMinusD.MouseButton1Click:Connect(function() triggerbotDelay = math.max(0.01, triggerbotDelay - 0.01); delayLabel.Text = "DELAY TRIGGER: " .. string.format("%.0f", triggerbotDelay * 1000) .. " ms" end)
    btnPlusD.MouseButton1Click:Connect(function() triggerbotDelay = math.min(0.5, triggerbotDelay + 0.01); delayLabel.Text = "DELAY TRIGGER: " .. string.format("%.0f", triggerbotDelay * 1000) .. " ms" end)

    local keyLabel = makeInfoLabel(rightSection, "TECLA AIMBOT: " .. tostring(aimbotToggleKey):gsub("Enum.KeyCode.", ""), 346)
    local btnChangeKey = Instance.new("TextButton"); btnChangeKey.Size = UDim2.fromOffset(100, 30); btnChangeKey.Position = UDim2.new(0, 16, 0, 370); btnChangeKey.Text = "MUDAR"; btnChangeKey.BackgroundColor3 = THEME.BUTTON; btnChangeKey.TextColor3 = THEME.TEXT; btnChangeKey.Font = Enum.Font.Code; btnChangeKey.TextSize = 14; btnChangeKey.Parent = rightSection
    local keyChangeActive = false
    btnChangeKey.MouseButton1Click:Connect(function() keyChangeActive = true; btnChangeKey.Text = "AGUARDANDO..."; btnChangeKey.BackgroundColor3 = THEME.ACTIVE; notify("Pressione qualquer tecla para AIMBOT") end)

    local trigKeyLabel = makeInfoLabel(rightSection, "TECLA TRIGGER: " .. tostring(triggerbotKey):gsub("Enum.KeyCode.", ""), 418)
    local btnChangeTrigKey = Instance.new("TextButton"); btnChangeTrigKey.Size = UDim2.fromOffset(100, 30); btnChangeTrigKey.Position = UDim2.new(0, 16, 0, 442); btnChangeTrigKey.Text = "MUDAR"; btnChangeTrigKey.BackgroundColor3 = THEME.BUTTON; btnChangeTrigKey.TextColor3 = THEME.TEXT; btnChangeTrigKey.Font = Enum.Font.Code; btnChangeTrigKey.TextSize = 14; btnChangeTrigKey.Parent = rightSection
    local trigKeyChangeActive = false
    btnChangeTrigKey.MouseButton1Click:Connect(function() trigKeyChangeActive = true; btnChangeTrigKey.Text = "AGUARDANDO..."; btnChangeTrigKey.BackgroundColor3 = THEME.ACTIVE; notify("Pressione qualquer tecla para TRIGGERBOT") end)

    UserInputService.InputBegan:Connect(function(input, gp)
        if gp then return end
        if keyChangeActive and input.KeyCode ~= Enum.KeyCode.Unknown then
            aimbotToggleKey = input.KeyCode
            keyLabel.Text = "TECLA AIMBOT: " .. tostring(aimbotToggleKey):gsub("Enum.KeyCode.", "")
            btnChangeKey.Text = "MUDAR"; btnChangeKey.BackgroundColor3 = THEME.BUTTON; keyChangeActive = false
            notify("Tecla AIMBOT: " .. tostring(aimbotToggleKey):gsub("Enum.KeyCode.", ""))
            local term = homePage:FindFirstChild("STATUS") and homePage:FindFirstChild("STATUS"):FindFirstChildWhichIsA("TextLabel")
            if term then
                term.Text = "> forest_core 3.3 carregado\n> team check: " .. (teamCheckEnabled and "ROBUSTO" or "DESATIVADO") .. "\n> filtro de mortos: ATIVO\n> tecla aimbot: " .. tostring(aimbotToggleKey):gsub("Enum.KeyCode.", "") .. "\n> tecla trigger: " .. tostring(triggerbotKey):gsub("Enum.KeyCode.", "") .. "\n> aguardando..."
            end
        end
        if trigKeyChangeActive and input.KeyCode ~= Enum.KeyCode.Unknown then
            triggerbotKey = input.KeyCode
            trigKeyLabel.Text = "TECLA TRIGGER: " .. tostring(triggerbotKey):gsub("Enum.KeyCode.", "")
            btnChangeTrigKey.Text = "MUDAR"; btnChangeTrigKey.BackgroundColor3 = THEME.BUTTON; trigKeyChangeActive = false
            notify("Tecla TRIGGERBOT: " .. tostring(triggerbotKey):gsub("Enum.KeyCode.", ""))
            local term = homePage:FindFirstChild("STATUS") and homePage:FindFirstChild("STATUS"):FindFirstChildWhichIsA("TextLabel")
            if term then
                term.Text = "> forest_core 3.3 carregado\n> team check: " .. (teamCheckEnabled and "ROBUSTO" or "DESATIVADO") .. "\n> filtro de mortos: ATIVO\n> tecla aimbot: " .. tostring(aimbotToggleKey):gsub("Enum.KeyCode.", "") .. "\n> tecla trigger: " .. tostring(triggerbotKey):gsub("Enum.KeyCode.", "") .. "\n> aguardando..."
            end
        end
    end)
end

-- SETTINGS (igual)
do
    local left = makeSection(settingsPage, "CONFIGURAÇÕES", UDim2.new(0, 0, 0, 0), UDim2.new(0.5, -6, 1, 0))
    local right = makeSection(settingsPage, "INTERFACE", UDim2.new(0.5, 6, 0, 0), UDim2.new(0.5, -6, 1, 0))
    makeToggle(left, "DESFOQUE DE FUNDO", UDim2.new(0, 12, 0, 56), SETTINGS.Blur, function(state) SETTINGS.Blur = state; blurHolder.Visible = state and isOpen ~= false; notify("DESFOQUE: " .. (state and "LIGADO" or "DESLIGADO")) end)
    makeToggle(left, "ANIMAÇÕES SUAVES", UDim2.new(0, 12, 0, 118), SETTINGS.SmoothAnimations, function(state) SETTINGS.SmoothAnimations = state; notify("ANIMAÇÕES SUAVES: " .. (state and "LIGADO" or "DESLIGADO")) end)
    makeToggle(left, "NOTIFICAÇÕES", UDim2.new(0, 12, 0, 180), SETTINGS.SystemNotifications, function(state) SETTINGS.SystemNotifications = state; if state then notify("NOTIFICAÇÕES: LIGADO") end end)
    makeInfoLabel(right, "COR DO TEMA: FOREST", 58)
    makeInfoLabel(right, "PRIMÁRIA: #2E8B57", 90)
    makeInfoLabel(right, "SECUNDÁRIA: #1F5F3F", 122)
    makeInfoLabel(right, "TEXTO: #D6E5DC", 154)
    makeInfoLabel(right, "ESTILO: CLEAN HACKER UI", 186)
    makeInfoLabel(right, "ABRIR/FECHAR: RIGHTSHIFT", 218)
end

-- CONSOLE
do
    local section = makeSection(consolePage, "CONSOLE", UDim2.new(0, 0, 0, 0), UDim2.new(1, 0, 1, 0))
    local output = Instance.new("TextLabel")
    output.BackgroundColor3 = THEME.PANEL_2
    output.Position = UDim2.new(0, 12, 0, 54)
    output.Size = UDim2.new(1, -24, 1, -66)
    output.BorderSizePixel = 0
    output.Font = Enum.Font.Code
    output.TextColor3 = THEME.ACTIVE_2
    output.TextSize = 15
    output.TextXAlignment = Enum.TextXAlignment.Left
    output.TextYAlignment = Enum.TextYAlignment.Top
    output.Text = table.concat({"> CONSOLE LITEN'S HUB 3.3", "> team check robusto (Team/TeamColor/leaderstats)", "> não mostra jogadores mortos/spectadores", "> aimbot com força ajustável", "> triggerbot: segurar tecla", "> mouse liberado com hub aberto", "> pronto..."}, "\n")
    output.Parent = section
    local outputCorner = Instance.new("UICorner")
    outputCorner.CornerRadius = UDim.new(0, 10)
    outputCorner.Parent = output
    local outputStroke = Instance.new("UIStroke")
    outputStroke.Color = THEME.STROKE_DARK
    outputStroke.Transparency = 0.15
    outputStroke.Parent = output
end

-- Sistema de abas
local tabs = {}
local pages = {
    HOME = homePage,
    SCRIPTS = scriptsPage,
    SETTINGS = settingsPage,
    CONSOLE = consolePage,
}
local currentTab = nil

local function setTab(tabName)
    currentTab = tabName
    for name, button in pairs(tabs) do
        local active = (name == tabName)
        TweenService:Create(button, getTweenInfo(0.18), { BackgroundColor3 = active and THEME.ACTIVE or THEME.BUTTON }):Play()
        local txt = button:FindFirstChild("ButtonText")
        local bar = button:FindFirstChild("ActiveBar")
        if txt then TweenService:Create(txt, getTweenInfo(0.18), { TextColor3 = active and Color3.fromRGB(255,255,255) or THEME.TEXT }):Play() end
        if bar then TweenService:Create(bar, getTweenInfo(0.18), { BackgroundTransparency = active and 0 or 1 }):Play() end
    end
    for name, page in pairs(pages) do page.Visible = (name == tabName) end
end

local function makeTab(name, order)
    local button = Instance.new("TextButton")
    button.Name = name
    button.LayoutOrder = order
    button.Size = UDim2.new(1, 0, 0, 40)
    button.BackgroundColor3 = THEME.BUTTON
    button.Text = ""
    button.AutoButtonColor = false
    button.Parent = navContainer
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 10)
    corner.Parent = button
    local stroke = Instance.new("UIStroke")
    stroke.Color = THEME.STROKE_DARK
    stroke.Transparency = 0.2
    stroke.Parent = button
    local bar = Instance.new("Frame")
    bar.Name = "ActiveBar"
    bar.BackgroundColor3 = Color3.fromRGB(255,255,255)
    bar.BackgroundTransparency = 1
    bar.BorderSizePixel = 0
    bar.Position = UDim2.new(0, 8, 0.5, -12)
    bar.Size = UDim2.fromOffset(4, 24)
    bar.Parent = button
    local barCorner = Instance.new("UICorner")
    barCorner.CornerRadius = UDim.new(1, 0)
    barCorner.Parent = bar
    local txt = Instance.new("TextLabel")
    txt.Name = "ButtonText"
    txt.BackgroundTransparency = 1
    txt.Position = UDim2.new(0, 22, 0, 0)
    txt.Size = UDim2.new(1, -28, 1, 0)
    txt.Font = Enum.Font.Code
    txt.Text = name
    txt.TextColor3 = THEME.TEXT
    txt.TextSize = 16
    txt.TextXAlignment = Enum.TextXAlignment.Left
    txt.Parent = button
    button.MouseEnter:Connect(function() if currentTab ~= name then TweenService:Create(button, getTweenInfo(0.15), { BackgroundColor3 = THEME.BUTTON_HOVER }):Play() end end)
    button.MouseLeave:Connect(function() if currentTab ~= name then TweenService:Create(button, getTweenInfo(0.15), { BackgroundColor3 = THEME.BUTTON }):Play() end end)
    button.MouseButton1Click:Connect(function() setTab(name); notify("ABA: " .. name) end)
    tabs[name] = button
end

makeTab("HOME", 1)
makeTab("SCRIPTS", 2)
makeTab("SETTINGS", 3)
makeTab("CONSOLE", 4)

setTab("HOME")

-- ========== FUNÇÕES DO HACK (COM isValidTarget) ==========
local function createDrawingObjects(plr)
    if drawingObjects[plr] then return drawingObjects[plr] end
    local objs = {}
    objs.box = Drawing.new("Square")
    objs.box.Thickness = 1.5
    objs.box.Color = espBoxColor
    objs.box.Filled = false
    objs.box.Visible = false
    objs.line = Drawing.new("Line")
    objs.line.Thickness = 1.5
    objs.line.Color = espLineColor
    objs.line.Visible = false
    objs.healthBar = Drawing.new("Square")
    objs.healthBar.Thickness = 0
    objs.healthBar.Filled = true
    objs.healthBar.Visible = false
    drawingObjects[plr] = objs
    return objs
end

local function updateESP()
    for _, other in pairs(Players:GetPlayers()) do
        if other == player then continue end
        if not isValidTarget(other) then
            if drawingObjects[other] then
                for _, obj in pairs(drawingObjects[other]) do if obj then obj.Visible = false end end
            end
            continue
        end
        local char = other.Character
        if not char then continue end
        local humanoid = char:FindFirstChild("Humanoid")
        local root = char:FindFirstChild("HumanoidRootPart")
        local head = char:FindFirstChild("Head")
        if not humanoid or humanoid.Health <= 0 or not root then continue end
        
        local health = humanoid.Health
        local maxHealth = humanoid.MaxHealth
        local healthPercent = math.clamp(health / maxHealth, 0, 1)
        
        local headPos = head and head.Position or (root.Position + Vector3.new(0, 2, 0))
        local rootPos = root.Position
        local headVector, headOnScreen = Camera:WorldToViewportPoint(headPos)
        local rootVector, rootOnScreen = Camera:WorldToViewportPoint(rootPos)
        if not headOnScreen and not rootOnScreen then continue end
        
        local objs = createDrawingObjects(other)
        local dist = (Camera.CFrame.Position - rootPos).Magnitude
        local boxHeight = math.clamp(300 / dist * 4, 30, 150)
        local boxWidth = boxHeight * 0.7
        local boxPos = Vector2.new(rootVector.X - boxWidth/2, rootVector.Y - boxHeight/2)
        
        if espBoxEnabled then
            objs.box.Size = Vector2.new(boxWidth, boxHeight)
            objs.box.Position = boxPos
            objs.box.Visible = true
        else
            objs.box.Visible = false
        end
        
        if espLineEnabled then
            local screenCenter = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y)
            local lineEnd = Vector2.new(rootVector.X, rootVector.Y - boxHeight/2)
            objs.line.From = screenCenter
            objs.line.To = lineEnd
            objs.line.Visible = true
        else
            objs.line.Visible = false
        end
        
        if espHealthBarEnabled then
            local barWidth = 40
            local barHeight = 6
            local barPos = Vector2.new(headVector.X - barWidth/2, headVector.Y - barHeight - 5)
            objs.healthBar.Size = Vector2.new(barWidth, barHeight)
            objs.healthBar.Position = barPos
            objs.healthBar.Color = healthPercent > 0.5 and healthColorGood or healthColorBad
            objs.healthBar.Visible = true
        else
            objs.healthBar.Visible = false
        end
    end
end

-- AIMBOT (filtrado)
local function getClosestPlayerInFOV()
    local closestDist = aimFOV
    local target = nil
    local mousePos = UserInputService:GetMouseLocation()
    for _, other in pairs(Players:GetPlayers()) do
        if other == player then continue end
        if not isValidTarget(other) then continue end
        local char = other.Character
        if not char then continue end
        local head = char:FindFirstChild("Head")
        local targetPart = head or char:FindFirstChild("HumanoidRootPart")
        if not targetPart then continue end
        local targetPos = targetPart.Position
        -- Wall check
        local origin = Camera.CFrame.Position
        local direction = (targetPos - origin).Unit * (targetPos - origin).Magnitude
        local rayParams = RaycastParams.new()
        rayParams.FilterType = Enum.RaycastFilterType.Blacklist
        rayParams.FilterDescendantsInstances = {player.Character, other.Character}
        local ray = workspace:Raycast(origin, direction, rayParams)
        if ray then
            local hitPlayer = ray.Instance:FindFirstAncestorOfClass("Player")
            if hitPlayer ~= other then continue end
        end
        local screenPos, onScreen = Camera:WorldToViewportPoint(targetPos)
        if not onScreen then continue end
        local distToMouse = (Vector2.new(screenPos.X, screenPos.Y) - mousePos).Magnitude
        if distToMouse < closestDist then
            closestDist = distToMouse
            target = targetPart
        end
    end
    return target
end

local function smoothAim(targetPart)
    if not targetPart then return end
    local targetPos = targetPart.Position
    local currentCF = Camera.CFrame
    local lookAt = CFrame.new(currentCF.Position, targetPos)
    local factor = aimStrength * (1 - aimSmooth)
    Camera.CFrame = currentCF:Lerp(lookAt, factor)
end

local function isMouseOverEnemy()
    local mouseTarget = Mouse.Target
    if not mouseTarget then return false end
    local character = mouseTarget:FindFirstAncestorOfClass("Model")
    if not character then return false end
    local plr = Players:GetPlayerFromCharacter(character)
    if not plr or plr == player then return false end
    return isValidTarget(plr)
end

-- TRIGGERBOT
RunService.RenderStepped:Connect(function()
    if triggerbotEnabled and UserInputService:IsKeyDown(triggerbotKey) then
        if isMouseOverEnemy() and tick() - lastTriggerShot >= triggerbotDelay then
            lastTriggerShot = tick()
            VirtualInput:SendMouseButtonEvent(Enum.UserInputType.MouseButton1, 0, true, false, Vector2.new(0,0))
            task.wait(0.01)
            VirtualInput:SendMouseButtonEvent(Enum.UserInputType.MouseButton1, 0, false, false, Vector2.new(0,0))
        end
    end
end)

-- LOOP PRINCIPAL
RunService.RenderStepped:Connect(function()
    if espBoxEnabled or espLineEnabled or espHealthBarEnabled then
        updateESP()
    else
        for plr, objs in pairs(drawingObjects) do
            if objs.box then objs.box.Visible = false end
            if objs.line then objs.line.Visible = false end
            if objs.healthBar then objs.healthBar.Visible = false end
        end
    end
    if aimbotEnabled then
        local targetPart = getClosestPlayerInFOV()
        if targetPart then smoothAim(targetPart) end
    end
end)

-- TECLA TOGGLE AIMBOT
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == aimbotToggleKey then
        aimbotEnabled = not aimbotEnabled
        notify("AIMBOT " .. (aimbotEnabled and "LIGADO" or "DESLIGADO"))
        local homeLeft = homePage:FindFirstChild("BEM-VINDO") and homePage:FindFirstChild("BEM-VINDO").Parent
        if homeLeft then
            for _, lbl in pairs(homeLeft:GetDescendants()) do
                if lbl:IsA("TextLabel") and lbl.Text:find("STATUS HACK") then
                    lbl.Text = "STATUS HACK: " .. (aimbotEnabled and "AIMBOT ON" or "TUDO OFF")
                end
            end
        end
        local scriptsLeft = scriptsPage:FindFirstChild("HACKS DE TIRO")
        if scriptsLeft then
            for _, btn in pairs(scriptsLeft:GetDescendants()) do
                if btn:IsA("TextButton") and btn.Parent and btn.Parent:FindFirstChildWhichIsA("TextLabel") and btn.Parent:FindFirstChildWhichIsA("TextLabel").Text == "AIMBOT (ATIVO)" then
                    local state = aimbotEnabled
                    local toggleBtn = btn
                    local knob = toggleBtn:FindFirstChildWhichIsA("Frame")
                    if state then
                        toggleBtn.BackgroundColor3 = THEME.ACTIVE
                        toggleBtn.TextColor3 = Color3.fromRGB(255,255,255)
                        if knob then knob.Position = UDim2.new(1, -27, 0.5, -12) end
                        toggleBtn.Text = "ON"
                    else
                        toggleBtn.BackgroundColor3 = THEME.BUTTON
                        toggleBtn.TextColor3 = THEME.SUBTEXT
                        if knob then knob.Position = UDim2.new(0, 3, 0.5, -12) end
                        toggleBtn.Text = "OFF"
                    end
                end
            end
        end
    end
end)

-- LIMPEZA
Players.PlayerRemoving:Connect(function(plr)
    if drawingObjects[plr] then
        for _, obj in pairs(drawingObjects[plr]) do
            if obj and obj.Destroy then obj:Destroy() end
        end
        drawingObjects[plr] = nil
    end
end)

closeButton.MouseEnter:Connect(function()
    TweenService:Create(closeButton, getTweenInfo(0.15), { BackgroundColor3 = THEME.CLOSE_HOVER }):Play()
end)
closeButton.MouseLeave:Connect(function()
    TweenService:Create(closeButton, getTweenInfo(0.15), { BackgroundColor3 = THEME.CLOSE }):Play()
end)

local isOpen = true
local openSize = UDim2.fromOffset(820, 500)
local closedSize = UDim2.fromOffset(820, 0)
local function setVisible(state)
    isOpen = state
    if state then
        setMouseLock(false)
        blurHolder.Visible = SETTINGS.Blur
        main.Visible = true
        main.Position = clampMainPosition(main.Position)
        TweenService:Create(main, getTweenInfo(0.25), { Size = openSize }):Play()
        TweenService:Create(main, getTweenInfo(0.25), { BackgroundTransparency = 0 }):Play()
    else
        setMouseLock(true)
        local t = TweenService:Create(main, getTweenInfo(0.22), { Size = closedSize })
        t:Play()
        t.Completed:Connect(function()
            if not isOpen then
                main.Visible = false
                blurHolder.Visible = false
            end
        end)
    end
end

closeButton.MouseButton1Click:Connect(function() setVisible(false) end)
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.RightShift then setVisible(not isOpen) end
end)

main.Size = UDim2.fromOffset(820, 0)
task.wait()
main.Position = clampMainPosition(UDim2.new(0, workspace.CurrentCamera.ViewportSize.X/2, 0, workspace.CurrentCamera.ViewportSize.Y/2))
setVisible(true)

notify("HACK 3.3 CARREGADO | TEAM CHECK ROBUSTO | NÃO MOSTRA MORTOS")
