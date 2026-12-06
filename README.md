local cloneref = cloneref or function(x) return x end
local function svc(name) return cloneref(game:GetService(name)) end

local Players = svc("Players")
local RunService = svc("RunService")
local UserInputService = svc("UserInputService")
local Workspace = svc("Workspace")
local Lighting = svc("Lighting")
local TeleportService = svc("TeleportService")
local HttpService = svc("HttpService")
local VirtualUser = svc("VirtualUser")
local okVIM, VIM = pcall(svc, "VirtualInputManager")
if not okVIM then VIM = nil end

local LocalPlayer = Players.LocalPlayer
local mouse = LocalPlayer:GetMouse()
local env = getgenv()

local defaults = {
    Aimbot = false, AimSmooth = 35,
    Silent = false, HitChance = 100,
    Trigger = false, TriggerRadius = 30, TriggerDelay = 0.12,
    FOV = 200, ShowFOV = true, Part = "Head",
    TeamCheck = true, WallCheck = true,
    ESPChams = false, ESPNames = false, ESPTeamColor = true, ESPMaxDist = 2000,
    FullBright = false,
    Speed = false, SpeedValue = 40,
    Fly = false, FlySpeed = 60,
    Noclip = false, InfJump = false,
    AntiAFK = true,
}

env.MilkMenuState = env.MilkMenuState or { cfg = {}, alive = false }
local state = env.MilkMenuState
local cfg = state.cfg
for k, v in pairs(defaults) do
    if cfg[k] == nil then cfg[k] = v end
end

if env.MilkMenuCleanup then
    pcall(env.MilkMenuCleanup)
end
state.alive = true
state.target, state.targetPos, state.targetDist = nil, nil, nil
state.camera = Workspace.CurrentCamera

env.MilkLightingOrig = env.MilkLightingOrig or {
    Brightness = Lighting.Brightness,
    ClockTime = Lighting.ClockTime,
    FogEnd = Lighting.FogEnd,
    GlobalShadows = Lighting.GlobalShadows,
    Ambient = Lighting.Ambient,
}

local connections = {}
local function track(conn)
    table.insert(connections, conn)
    return conn
end

local cleanup

-- hooks (instalados uma vez; leem o estado compartilhado)
if not env.MilkMenuHooked then
    env.MilkMenuHooked = true

    local rayMethods = {
        FindPartOnRay = true,
        FindPartOnRayWithIgnoreList = true,
        FindPartOnRayWithWhitelist = true,
    }

    local oldNamecall
    oldNamecall = hookmetamethod(game, "__namecall", newcclosure(function(self, ...)
        local method = getnamecallmethod()
        local s = env.MilkMenuState
        if s and s.alive and s.cfg.Silent and s.targetPos and not checkcaller()
            and math.random(1, 100) <= s.cfg.HitChance then
            local pos = s.targetPos
            if self == Workspace then
                if method == "Raycast" then
                    local args = table.pack(...)
                    local origin, dir = args[1], args[2]
                    if typeof(origin) == "Vector3" and typeof(dir) == "Vector3" then
                        args[2] = (pos - origin).Unit * dir.Magnitude
                        return oldNamecall(self, table.unpack(args, 1, args.n))
                    end
                elseif rayMethods[method] then
                    local args = table.pack(...)
                    local ray = args[1]
                    if typeof(ray) == "Ray" then
                        args[1] = Ray.new(ray.Origin, (pos - ray.Origin).Unit * ray.Direction.Magnitude)
                        return oldNamecall(self, table.unpack(args, 1, args.n))
                    end
                end
            elseif self == s.camera and (method == "ScreenPointToRay" or method == "ViewportPointToRay") then
                local ray = oldNamecall(self, ...)
                return Ray.new(ray.Origin, (pos - ray.Origin).Unit)
            end
        end
        return oldNamecall(self, ...)
    end))

    local oldIndex
    oldIndex = hookmetamethod(game, "__index", newcclosure(function(self, key)
        local s = env.MilkMenuState
        if s and s.alive and s.cfg.Silent and s.target and s.targetPos
            and self == mouse and not checkcaller()
            and math.random(1, 100) <= s.cfg.HitChance then
            if key == "Hit" then
                return CFrame.new(s.targetPos)
            elseif key == "Target" then
                return s.target
            end
        end
        return oldIndex(self, key)
    end))
end

-- alvo
local rayParams = RaycastParams.new()
rayParams.FilterType = Enum.RaycastFilterType.Exclude
rayParams.IgnoreWater = true

local function isAlive(char)
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    return hum ~= nil and hum.Health > 0
end

local function pickPart(char)
    local part = char:FindFirstChild(cfg.Part)
    if not part and cfg.Part == "UpperTorso" then
        part = char:FindFirstChild("Torso")
    end
    if not part then
        part = char:FindFirstChild("HumanoidRootPart")
    end
    if part and part:IsA("BasePart") then return part end
    return nil
end

local function isVisible(part, char, cam)
    local ignore = { char }
    if LocalPlayer.Character then
        table.insert(ignore, LocalPlayer.Character)
    end
    rayParams.FilterDescendantsInstances = ignore
    local origin = cam.CFrame.Position
    return Workspace:Raycast(origin, part.Position - origin, rayParams) == nil
end

local function updateTarget()
    local cam = Workspace.CurrentCamera
    state.camera = cam
    state.target, state.targetPos, state.targetDist = nil, nil, nil
    if not cam then return end
    if not (cfg.Aimbot or cfg.Silent or cfg.Trigger) then return end

    local center = cam.ViewportSize / 2
    local best, bestDist = nil, cfg.FOV
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer then
            local sameTeam = cfg.TeamCheck and plr.Team ~= nil and plr.Team == LocalPlayer.Team
            local char = plr.Character
            if not sameTeam and isAlive(char) then
                local part = pickPart(char)
                if part then
                    local v, onScreen = cam:WorldToViewportPoint(part.Position)
                    if onScreen then
                        local dist = (Vector2.new(v.X, v.Y) - center).Magnitude
                        if dist < bestDist and (not cfg.WallCheck or isVisible(part, char, cam)) then
                            best, bestDist = part, dist
                        end
                    end
                end
            end
        end
    end
    if best then
        state.target = best
        state.targetPos = best.Position
        state.targetDist = bestDist
    end
end

-- gui
local guiParent = (gethui and gethui()) or svc("CoreGui")

local COL = {
    bg = Color3.fromRGB(18, 18, 20),
    panel = Color3.fromRGB(30, 30, 34),
    side = Color3.fromRGB(24, 24, 27),
    off = Color3.fromRGB(58, 58, 64),
    accent = Color3.fromRGB(70, 120, 220),
    text = Color3.fromRGB(235, 235, 238),
    dim = Color3.fromRGB(150, 150, 158),
}

local function create(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    if parent then o.Parent = parent end
    return o
end

local function round(o, r)
    create("UICorner", { CornerRadius = UDim.new(0, r or 6) }, o)
end

local gui = create("ScreenGui", {
    Name = "MilkJefin",
    ResetOnSpawn = false,
    IgnoreGuiInset = true,
    DisplayOrder = 999,
}, guiParent)

local espFolder = create("Folder", { Name = "MilkESP" }, guiParent)

local fovCircle = create("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5),
    Position = UDim2.fromScale(0.5, 0.5),
    BackgroundTransparency = 1,
    Active = false,
    Visible = false,
}, gui)
round(fovCircle, 1000)
create("UIStroke", { Thickness = 1.5, Color = COL.text, Transparency = 0.45 }, fovCircle)

local function makeDraggable(handle, target, onTap)
    local dragInput, startPos, startUI, moved
    track(handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch
            or input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragInput = input
            startPos = input.Position
            startUI = target.Position
            moved = false
        end
    end))
    track(UserInputService.InputChanged:Connect(function(input)
        if dragInput and (input == dragInput or input.UserInputType == Enum.UserInputType.MouseMovement) then
            local delta = input.Position - startPos
            if delta.Magnitude > 6 then moved = true end
            if moved then
                target.Position = UDim2.new(
                    startUI.X.Scale, startUI.X.Offset + delta.X,
                    startUI.Y.Scale, startUI.Y.Offset + delta.Y
                )
            end
        end
    end))
    track(UserInputService.InputEnded:Connect(function(input)
        if dragInput and input == dragInput then
            dragInput = nil
            if not moved and onTap then onTap() end
        end
    end))
end

local vp = (Workspace.CurrentCamera and Workspace.CurrentCamera.ViewportSize) or Vector2.new(800, 400)
local W = math.min(360, vp.X - 24)
local H = math.min(270, vp.Y - 70)

local window = create("Frame", {
    Size = UDim2.fromOffset(W, H),
    Position = UDim2.fromOffset(math.floor((vp.X - W) / 2), math.floor((vp.Y - H) / 2)),
    BackgroundColor3 = COL.bg,
    BorderSizePixel = 0,
}, gui)
round(window, 10)
create("UIStroke", { Thickness = 1, Color = COL.off }, window)

local titleBar = create("Frame", {
    Size = UDim2.new(1, 0, 0, 28),
    BackgroundTransparency = 1,
}, window)
create("TextLabel", {
    Size = UDim2.new(1, -16, 1, 0),
    Position = UDim2.fromOffset(12, 0),
    BackgroundTransparency = 1,
    Text = "Jefin Menu",
    TextColor3 = COL.text,
    TextXAlignment = Enum.TextXAlignment.Left,
    Font = Enum.Font.GothamBold,
    TextSize = 14,
}, titleBar)
makeDraggable(titleBar, window)

local sidebar = create("Frame", {
    Position = UDim2.fromOffset(6, 30),
    Size = UDim2.new(0, 84, 1, -36),
    BackgroundColor3 = COL.side,
    BorderSizePixel = 0,
}, window)
round(sidebar, 8)

local avatar = create("ImageLabel", {
    AnchorPoint = Vector2.new(0.5, 0),
    Position = UDim2.new(0.5, 0, 0, 8),
    Size = UDim2.fromOffset(44, 44),
    BackgroundColor3 = COL.panel,
    BorderSizePixel = 0,
}, sidebar)
round(avatar, 22)
task.spawn(function()
    local ok, img = pcall(function()
        return Players:GetUserThumbnailAsync(
            LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100
        )
    end)
    if ok and avatar.Parent then avatar.Image = img end
end)

create("TextLabel", {
    Position = UDim2.fromOffset(4, 56),
    Size = UDim2.new(1, -8, 0, 16),
    BackgroundTransparency = 1,
    Text = LocalPlayer.DisplayName,
    TextColor3 = COL.dim,
    Font = Enum.Font.Gotham,
    TextSize = 11,
    TextTruncate = Enum.TextTruncate.AtEnd,
}, sidebar)

local tabHolder = create("Frame", {
    Position = UDim2.fromOffset(4, 78),
    Size = UDim2.new(1, -8, 1, -82),
    BackgroundTransparency = 1,
}, sidebar)
create("UIListLayout", { Padding = UDim.new(0, 4) }, tabHolder)

local content = create("Frame", {
    Position = UDim2.fromOffset(96, 34),
    Size = UDim2.new(1, -102, 1, -40),
    BackgroundTransparency = 1,
}, window)

local pages, tabButtons = {}, {}
local function selectTab(name)
    for n, p in pairs(pages) do p.Visible = (n == name) end
    for n, b in pairs(tabButtons) do
        b.BackgroundColor3 = (n == name) and COL.accent or COL.panel
    end
end

local function addTab(name)
    local btn = create("TextButton", {
        Size = UDim2.new(1, 0, 0, 30),
        BackgroundColor3 = COL.panel,
        Text = name,
        TextColor3 = COL.text,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        AutoButtonColor = false,
        BorderSizePixel = 0,
    }, tabHolder)
    round(btn, 6)
    local page = create("ScrollingFrame", {
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        BorderSizePixel = 0,
        ScrollBarThickness = 3,
        CanvasSize = UDim2.new(),
        AutomaticCanvasSize = Enum.AutomaticSize.Y,
        Visible = false,
    }, content)
    create("UIListLayout", { Padding = UDim.new(0, 4) }, page)
    pages[name] = page
    tabButtons[name] = btn
    track(btn.Activated:Connect(function() selectTab(name) end))
    return page
end

local function addToggle(page, text, key, onChange)
    local row = create("TextButton", {
        Size = UDim2.new(1, -6, 0, 32),
        BackgroundColor3 = COL.panel,
        Text = "",
        AutoButtonColor = false,
        BorderSizePixel = 0,
    }, page)
    round(row)
    create("TextLabel", {
        Position = UDim2.fromOffset(10, 0),
        Size = UDim2.new(1, -60, 1, 0),
        BackgroundTransparency = 1,
        Text = text,
        TextColor3 = COL.text,
        TextXAlignment = Enum.TextXAlignment.Left,
        Font = Enum.Font.Gotham,
        TextSize = 12,
    }, row)
    local box = create("Frame", {
        AnchorPoint = Vector2.new(1, 0.5),
        Position = UDim2.new(1, -8, 0.5, 0),
        Size = UDim2.fromOffset(36, 18),
        BorderSizePixel = 0,
    }, row)
    round(box, 9)
    local knob = create("Frame", {
        Size = UDim2.fromOffset(14, 14),
        BackgroundColor3 = COL.text,
        BorderSizePixel = 0,
    }, box)
    round(knob, 7)
    local function render()
        box.BackgroundColor3 = cfg[key] and COL.accent or COL.off
        knob.Position = cfg[key] and UDim2.fromOffset(20, 2) or UDim2.fromOffset(2, 2)
    end
    render()
    track(row.Activated:Connect(function()
        cfg[key] = not cfg[key]
        render()
        if onChange then onChange(cfg[key]) end
    end))
end

local function addSlider(page, text, key, min, max, step, onChange)
    local row = create("Frame", {
        Size = UDim2.new(1, -6, 0, 46),
        BackgroundColor3 = COL.panel,
        BorderSizePixel = 0,
    }, page)
    round(row)
    local label = create("TextLabel", {
        Position = UDim2.fromOffset(10, 4),
        Size = UDim2.new(1, -20, 0, 16),
        BackgroundTransparency = 1,
        TextColor3 = COL.text,
        TextXAlignment = Enum.TextXAlignment.Left,
        Font = Enum.Font.Gotham,
        TextSize = 12,
    }, row)
    local bar = create("Frame", {
        Position = UDim2.fromOffset(10, 28),
        Size = UDim2.new(1, -20, 0, 8),
        BackgroundColor3 = COL.off,
        BorderSizePixel = 0,
    }, row)
    round(bar, 4)
    local fill = create("Frame", {
        Size = UDim2.fromScale(0, 1),
        BackgroundColor3 = COL.accent,
        BorderSizePixel = 0,
    }, bar)
    round(fill, 4)
    local hit = create("TextButton", {
        Position = UDim2.fromOffset(0, 20),
        Size = UDim2.new(1, 0, 0, 26),
        BackgroundTransparency = 1,
        Text = "",
    }, row)

    local function render()
        local rel = (cfg[key] - min) / (max - min)
        fill.Size = UDim2.fromScale(math.clamp(rel, 0, 1), 1)
        label.Text = text .. ": " .. tostring(cfg[key])
    end
    local function setFromX(x)
        local rel = math.clamp((x - bar.AbsolutePosition.X) / math.max(bar.AbsoluteSize.X, 1), 0, 1)
        local v = min + rel * (max - min)
        v = math.floor(v / step + 0.5) * step
        v = tonumber(string.format("%.3f", v))
        cfg[key] = v
        render()
        if onChange then onChange(v) end
    end

    local dragging
    track(hit.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.Touch
            or input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = input
            page.ScrollingEnabled = false
            setFromX(input.Position.X)
        end
    end))
    track(UserInputService.InputChanged:Connect(function(input)
        if dragging and (input == dragging or input.UserInputType == Enum.UserInputType.MouseMovement) then
            setFromX(input.Position.X)
        end
    end))
    track(UserInputService.InputEnded:Connect(function(input)
        if dragging and input == dragging then
            dragging = nil
            page.ScrollingEnabled = true
        end
    end))
    render()
end

local function addCycle(page, text, key, options)
    local row = create("TextButton", {
        Size = UDim2.new(1, -6, 0, 32),
        BackgroundColor3 = COL.panel,
        TextColor3 = COL.text,
        Font = Enum.Font.Gotham,
        TextSize = 12,
        AutoButtonColor = false,
        BorderSizePixel = 0,
    }, page)
    round(row)
    local function render() row.Text = text .. ": " .. tostring(cfg[key]) end
    render()
    track(row.Activated:Connect(function()
        local idx = table.find(options, cfg[key]) or 0
        cfg[key] = options[(idx % #options) + 1]
        render()
    end))
end

local function addButton(page, text, fn)
    local row = create("TextButton", {
        Size = UDim2.new(1, -6, 0, 32),
        BackgroundColor3 = COL.panel,
        Text = text,
        TextColor3 = COL.text,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
        AutoButtonColor = true,
        BorderSizePixel = 0,
    }, page)
    round(row)
    track(row.Activated:Connect(function() fn(row) end))
    return row
end

local function flash(btn, text, original)
    btn.Text = text
    task.delay(2, function()
        if btn.Parent then btn.Text = original end
    end)
end

-- fullbright
local function restoreLighting()
    for k, v in pairs(env.MilkLightingOrig) do
        pcall(function() Lighting[k] = v end)
    end
end

-- server hop
local function serverHop()
    local req = request or http_request or (syn and syn.request)
    if not req then return false end
    local ok, res = pcall(req, {
        Url = ("https://games.roblox.com/v1/games/%d/servers/Public?sortOrder=Asc&limit=100"):format(game.PlaceId),
        Method = "GET",
    })
    if not ok or not res or not res.Body then return false end
    local ok2, data = pcall(HttpService.JSONDecode, HttpService, res.Body)
    if not ok2 or type(data) ~= "table" or type(data.data) ~= "table" then return false end
    for _, s in ipairs(data.data) do
        if s.id ~= game.JobId and s.playing < s.maxPlayers then
            pcall(TeleportService.TeleportToPlaceInstance, TeleportService, game.PlaceId, s.id, LocalPlayer)
            return true
        end
    end
    return false
end

-- abas
local combate = addTab("Combate")
addToggle(combate, "Aimbot", "Aimbot")
addSlider(combate, "Força do aimbot", "AimSmooth", 1, 100, 1)
addToggle(combate, "Silent aim", "Silent")
addSlider(combate, "Chance de acerto %", "HitChance", 1, 100, 1)
addToggle(combate, "Triggerbot", "Trigger")
addSlider(combate, "Raio do trigger (px)", "TriggerRadius", 5, 100, 1)
addSlider(combate, "Delay do trigger (s)", "TriggerDelay", 0.05, 0.5, 0.01)
addSlider(combate, "FOV (px)", "FOV", 50, 500, 5, function(v)
    fovCircle.Size = UDim2.fromOffset(v * 2, v * 2)
end)
addToggle(combate, "Mostrar FOV", "ShowFOV")
addCycle(combate, "Parte alvo", "Part", { "Head", "UpperTorso", "HumanoidRootPart" })
addToggle(combate, "Ignorar meu time", "TeamCheck")
addToggle(combate, "Checar parede", "WallCheck")

local visual = addTab("Visual")
addToggle(visual, "Chams", "ESPChams")
addToggle(visual, "Nome / dist / vida", "ESPNames")
addToggle(visual, "Cor do time", "ESPTeamColor")
addSlider(visual, "Distância máx", "ESPMaxDist", 100, 5000, 50)
addToggle(visual, "Fullbright", "FullBright", function(on)
    if not on then restoreLighting() end
end)

local mover = addTab("Mover")
addToggle(mover, "Velocidade", "Speed")
addSlider(mover, "Valor da velocidade", "SpeedValue", 16, 150, 1)
addToggle(mover, "Voar", "Fly")
addSlider(mover, "Velocidade do voo", "FlySpeed", 20, 200, 5)
addToggle(mover, "Noclip", "Noclip")
addToggle(mover, "Pulo infinito", "InfJump")

local misc = addTab("Misc")
addToggle(misc, "Anti-AFK", "AntiAFK")
addButton(misc, "Rejoin", function()
    pcall(TeleportService.Teleport, TeleportService, game.PlaceId, LocalPlayer)
end)
addButton(misc, "Trocar de servidor", function(btn)
    flash(btn, serverHop() and "indo..." or "nenhum servidor", "Trocar de servidor")
end)
addButton(misc, "Descarregar menu", function()
    if cleanup then cleanup() end
end)

selectTab("Combate")
fovCircle.Size = UDim2.fromOffset(cfg.FOV * 2, cfg.FOV * 2)

-- botão flutuante
local floatBtn = create("TextButton", {
    Size = UDim2.fromOffset(40, 40),
    Position = UDim2.fromOffset(12, 110),
    BackgroundColor3 = COL.accent,
    Text = "M",
    TextColor3 = COL.text,
    Font = Enum.Font.GothamBold,
    TextSize = 18,
    AutoButtonColor = false,
    BorderSizePixel = 0,
}, gui)
round(floatBtn, 20)
makeDraggable(floatBtn, floatBtn, function()
    window.Visible = not window.Visible
end)

-- esp
local esp = {}

local function removeESP(plr)
    local o = esp[plr]
    if o then
        pcall(function() o.hl:Destroy() end)
        pcall(function() o.bb:Destroy() end)
        esp[plr] = nil
    end
end

local function buildESP(char, root)
    local hl = create("Highlight", {
        Adornee = char,
        FillTransparency = 0.6,
        OutlineTransparency = 0,
        DepthMode = Enum.HighlightDepthMode.AlwaysOnTop,
    }, espFolder)
    local bb = create("BillboardGui", {
        Adornee = root,
        Size = UDim2.fromOffset(130, 34),
        StudsOffset = Vector3.new(0, 3, 0),
        AlwaysOnTop = true,
    }, espFolder)
    local lbl = create("TextLabel", {
        Size = UDim2.fromScale(1, 1),
        BackgroundTransparency = 1,
        TextColor3 = COL.text,
        TextStrokeTransparency = 0.4,
        Font = Enum.Font.GothamMedium,
        TextSize = 12,
    }, bb)
    return { char = char, hl = hl, bb = bb, lbl = lbl }
end

local function updateESP()
    local myChar = LocalPlayer.Character
    local myRoot = myChar and myChar:FindFirstChild("HumanoidRootPart")
    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= LocalPlayer then
            local char = plr.Character
            local hum = char and char:FindFirstChildOfClass("Humanoid")
            local root = char and char:FindFirstChild("HumanoidRootPart")
            local dist = (myRoot and root) and (myRoot.Position - root.Position).Magnitude or 0
            local want = (cfg.ESPChams or cfg.ESPNames) and hum and root
                and hum.Health > 0 and dist <= cfg.ESPMaxDist
            if want then
                local obj = esp[plr]
                if obj and obj.char ~= char then
                    removeESP(plr)
                    obj = nil
                end
                if not obj then
                    obj = buildESP(char, root)
                    esp[plr] = obj
                end
                local color = (cfg.ESPTeamColor and plr.Team) and plr.TeamColor.Color
                    or Color3.fromRGB(235, 70, 70)
                obj.hl.Enabled = cfg.ESPChams
                obj.hl.FillColor = color
                obj.hl.OutlineColor = COL.text
                obj.bb.Enabled = cfg.ESPNames
                obj.lbl.TextColor3 = color
                obj.lbl.Text = string.format(
                    "%s\n%dm  %d%%",
                    plr.DisplayName,
                    math.floor(dist + 0.5),
                    math.floor(hum.Health / math.max(hum.MaxHealth, 1) * 100)
                )
            else
                removeESP(plr)
            end
        end
    end
end

track(Players.PlayerRemoving:Connect(removeESP))

-- loops
RunService:BindToRenderStep("MilkAim", Enum.RenderPriority.Camera.Value + 1, function()
    if not state.alive then return end
    pcall(updateTarget)
    fovCircle.Visible = cfg.ShowFOV and (cfg.Aimbot or cfg.Silent or cfg.Trigger)
    if cfg.Aimbot and state.target and state.camera then
        local cam = state.camera
        local alpha = math.clamp(cfg.AimSmooth, 1, 100) / 100
        cam.CFrame = cam.CFrame:Lerp(CFrame.lookAt(cam.CFrame.Position, state.targetPos), alpha)
    end
end)

local lastShot, espAcc = 0, 0
track(RunService.Heartbeat:Connect(function(dt)
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    local root = char and char:FindFirstChild("HumanoidRootPart")

    if hum and root and hum.Health > 0 then
        if cfg.Fly then
            local cam = Workspace.CurrentCamera
            local md = hum.MoveDirection
            if cam and md.Magnitude > 0 then
                local look = cam.CFrame.LookVector
                local rightV = cam.CFrame.RightVector
                local flatLook = Vector3.new(look.X, 0, look.Z)
                local flatRight = Vector3.new(rightV.X, 0, rightV.Z)
                flatLook = flatLook.Magnitude > 0.001 and flatLook.Unit or Vector3.zero
                flatRight = flatRight.Magnitude > 0.001 and flatRight.Unit or Vector3.zero
                local fwd = md:Dot(flatLook)
                local side = md:Dot(flatRight)
                root.AssemblyLinearVelocity = (look * fwd + rightV * side) * cfg.FlySpeed
            else
                root.AssemblyLinearVelocity = Vector3.zero
            end
        elseif cfg.Speed then
            local md = hum.MoveDirection
            if md.Magnitude > 0 then
                local v = root.AssemblyLinearVelocity
                root.AssemblyLinearVelocity = Vector3.new(md.X * cfg.SpeedValue, v.Y, md.Z * cfg.SpeedValue)
            end
        end
    end

    if cfg.Trigger and state.target and state.targetDist
        and state.targetDist <= cfg.TriggerRadius
        and os.clock() - lastShot >= cfg.TriggerDelay then
        lastShot = os.clock()
        local tool = char and char:FindFirstChildOfClass("Tool")
        if tool then
            pcall(function() tool:Activate() end)
        elseif VIM and state.camera then
            local c = state.camera.ViewportSize / 2
            pcall(function()
                VIM:SendMouseButtonEvent(c.X, c.Y, 0, true, game, 0)
                VIM:SendMouseButtonEvent(c.X, c.Y, 0, false, game, 0)
            end)
        end
    end

    if cfg.FullBright then
        Lighting.Brightness = 2
        Lighting.ClockTime = 14
        Lighting.FogEnd = 1e6
        Lighting.GlobalShadows = false
        Lighting.Ambient = Color3.fromRGB(178, 178, 178)
    end

    espAcc += dt
    if espAcc >= 0.1 then
        espAcc = 0
        pcall(updateESP)
    end
end))

track(RunService.Stepped:Connect(function()
    if not cfg.Noclip then return end
    local char = LocalPlayer.Character
    if not char then return end
    for _, p in ipairs(char:GetDescendants()) do
        if p:IsA("BasePart") and p.CanCollide then
            p.CanCollide = false
        end
    end
end))

track(UserInputService.JumpRequest:Connect(function()
    if not cfg.InfJump then return end
    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
end))

track(LocalPlayer.Idled:Connect(function()
    if not cfg.AntiAFK then return end
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end))

cleanup = function()
    state.alive = false
    state.target, state.targetPos, state.targetDist = nil, nil, nil
    pcall(function() RunService:UnbindFromRenderStep("MilkAim") end)
    for _, c in ipairs(connections) do
        pcall(function() c:Disconnect() end)
    end
    table.clear(connections)
    for plr in pairs(esp) do removeESP(plr) end
    restoreLighting()
    pcall(function() gui:Destroy() end)
    pcall(function() espFolder:Destroy() end)
    env.MilkMenuCleanup = nil
end
env.MilkMenuCleanup = cleanup
