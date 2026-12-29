local PLACE_STEAL_AN_EGG = 107778070777162
local BASE_URL = "https://raw.githubusercontent.com/teddyhubdev/diepvy/refs/heads/main/"
local LOCAL_MAP = {
    [PLACE_STEAL_AN_EGG] = {
        localFile = "03_TeddyHub_StealAnEgg.lua",
        remoteFile = "StealAnEgg.lua",
    },
    default = {
        localFile = "01_TeddyHub_BloxFruits.lua",
        remoteFile = "BloxFruits.lua",
    },
}

local function loadChunkSource(entry)
    if type(isfile) == "function" and type(readfile) == "function" then
        local okExists, exists = pcall(isfile, entry.localFile)
        if okExists and exists then
            local okRead, content = pcall(readfile, entry.localFile)
            if okRead and type(content) == "string" and #content > 0 then
                return content
            end
        end
    end
    return game:HttpGet(BASE_URL .. entry.remoteFile)
end

local entry = LOCAL_MAP[game.PlaceId] or LOCAL_MAP.default
local ok, err = pcall(function()
    local source = loadChunkSource(entry)
    local chunk, compileErr = loadstring(source)
    if not chunk then
        error(compileErr or "failed to compile hub chunk")
    end
    return chunk()
end)

if not ok then
    warn("[TeddyHub] load failed: " .. tostring(err))
end
