-- LocalScript dentro do TeleportGui (StarterGui)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local teleportEvent = ReplicatedStorage:WaitForChild("TeleportRequest")

local screenGui = script.Parent
local frame = screenGui:WaitForChild("Frame")
local targetBox = frame:WaitForChild("TargetBox")
local button = frame:WaitForChild("TeleportButton")

-- Mensagens rápidas na GUI (cria um pequeno Label dinamicamente)
local function showTempMessage(text)
    local msg = Instance.new("TextLabel")
    msg.Size = UDim2.new(0,200,0,30)
    msg.Position = UDim2.new(0.5, -100, 0, 60)
    msg.Text = text
    msg.BackgroundTransparency = 0.5
    msg.Parent = frame
    delay(2, function()
        msg:Destroy()
    end)
end

button.Activated:Connect(function()
    local targetName = targetBox.Text:match("%S+") -- pega primeiro token não vazio
    if not targetName or targetName == "" then
        showTempMessage("Digite o nome do jogador.")
        return
    end

    teleportEvent:FireServer(targetName)
end)

-- Receber feedback do servidor
teleportEvent.OnClientEvent:Connect(function(response)
    if response == "NOT_FOUND" then
        showTempMessage("Jogador não encontrado.")
    elseif response == "TARGET_NO_CHARACTER" then
        showTempMessage("Alvo sem personagem.")
    elseif response == "NO_CHARACTER" then
        showTempMessage("Seu personagem está ausente.")
    elseif response == "SUCCESS" then
        showTempMessage("Teleportado com sucesso!")
    else
        -- qualquer outra mensagem
        showTempMessage(tostring(response))
    end
end)

-- Opcional: popular botões com os nomes dos jogadores (lista rápida)
local playersListFrame = frame:FindFirstChild("PlayersList") -- opcional ScrollingFrame
if playersListFrame then
    local function refreshList()
        playersListFrame:ClearAllChildren()
        for _, p in ipairs(Players:GetPlayers()) do
            local btn = Instance.new("TextButton")
            btn.Size = UDim2.new(1, -4, 0, 30)
            btn.Text = p.Name
            btn.Parent = playersListFrame
            btn.Activated:Connect(function()
                targetBox.Text = p.Name
            end)
        end
    end
    Players.PlayerAdded:Connect(refreshList)
    Players.PlayerRemoving:Connect(refreshList)
    refreshList()
end
