# cc-aircraft-display-- 3D дисплей положения самолета для Void Power Glass Screen
local component = require("component")
local event = require("event")
local term = require("term")
local math = require("math")

-- Поиск компонентов
local glassScreen = component.glass_screen or component.vp_glass_screen
local gps = component.gps

-- Проверка наличия компонентов
if not glassScreen then
    print("Ошибка: Glass Screen не найден!")
    return
end

if not gps then
    print("Ошибка: GPS модуль не найден!")
    return
end

-- Конфигурация дисплея
local config = {
    width = 80,
    height = 25,
    refreshRate = 0.5,
    scale = 10,
    centerX = 40,
    centerY = 12,
    centerZ = 0
}

-- Данные самолета
local aircraft = {
    x = 0, y = 0, z = 0,
    pitch = 0, -- тангаж (наклон вперед/назад)
    roll = 0,  -- крен (наклон влево/вправо)
    yaw = 0,   -- рыскание (поворот)
    speed = 0,
    altitude = 0
}

-- Функции для 3D отображения
local function drawHorizon()
    -- Линия горизонта
    local horizonY = config.centerY + math.sin(aircraft.roll) * 5
    
    glassScreen.setBackground(0x0000FF) -- синий (небо)
    glassScreen.fill(1, 1, config.width, horizonY)
    
    glassScreen.setBackground(0x00FF00) -- зеленый (земля)
    glassScreen.fill(1, horizonY + 1, config.width, config.height)
    
    -- Линия горизонта
    glassScreen.setBackground(0xFFFFFF)
    glassScreen.fill(1, horizonY, config.width, horizonY)
end

local function drawAircraftIndicator()
    local centerX = config.centerX
    local centerY = config.centerY
    
    -- Основной индикатор самолета
    glassScreen.setBackground(0xFF0000)
    glassScreen.fill(centerX - 2, centerY - 1, centerX + 2, centerY + 1)
    
    -- Крылья с учетом крена
    local wingLength = 8
    local wingOffsetX = math.sin(aircraft.roll) * 3
    local wingOffsetY = math.cos(aircraft.roll) * 3
    
    glassScreen.fill(centerX - wingLength, centerY + wingOffsetY, centerX - 3, centerY + wingOffsetY)
    glassScreen.fill(centerX + 3, centerY - wingOffsetY, centerX + wingLength, centerY - wingOffsetY)
    
    -- Носовая часть с учетом тангажа
    local noseOffset = math.sin(aircraft.pitch) * 4
    glassScreen.fill(centerX, centerY - noseOffset, centerX + 6, centerY - noseOffset)
end

local function drawAttitudeIndicator()
    -- Индикатор тангажа
    local pitchLines = 5
    for i = -pitchLines, pitchLines do
        local yPos = config.centerY + i * 2 + math.sin(aircraft.pitch) * 10
        if yPos >= 1 and yPos <= config.height then
            glassScreen.setBackground(0xFFFFFF)
            glassScreen.fill(config.centerX - 15, yPos, config.centerX - 10, yPos)
            glassScreen.setBackground(0x000000)
            glassScreen.set(config.centerX - 12, yPos, tostring(math.abs(i * 5)))
        end
    end
end

local function drawCompass()
    -- Компас (рыскание)
    local heading = math.deg(aircraft.yaw) % 360
    glassScreen.setBackground(0x000000)
    glassScreen.setForeground(0xFFFFFF)
    
    glassScreen.fill(config.width - 20, 2, config.width - 2, 4)
    glassScreen.set(config.width - 19, 3, string.format("HDG: %03d°", heading))
    
    -- Роза ветров
    local directions = {"N", "NE", "E", "SE", "S", "SW", "W", "NW"}
    local dirIndex = math.floor((heading + 22.5) / 45) % 8 + 1
    glassScreen.set(config.width - 10, 2, directions[dirIndex])
end

local function drawAltitudeSpeed()
    -- Высота и скорость
    glassScreen.setBackground(0x000000)
    glassScreen.setForeground(0xFFFFFF)
    
    glassScreen.fill(2, 2, 20, 6)
    glassScreen.set(3, 3, string.format("ALT: %dm", aircraft.altitude))
    glassScreen.set(3, 4, string.format("SPD: %dm/s", aircraft.speed))
    glassScreen.set(3, 5, string.format("POS: %d,%d,%d", aircraft.x, aircraft.y, aircraft.z))
end

local function drawArtificialHorizon()
    -- Искусственный горизонт
    drawHorizon()
    drawAircraftIndicator()
    drawAttitudeIndicator()
    drawCompass()
    drawAltitudeSpeed()
end

local function updateGPSData()
    local success, x, y, z = pcall(gps.locate, 2)
    if success and x then
        aircraft.x, aircraft.y, aircraft.z = x, y, z
        aircraft.altitude = y
        
        -- Расчет скорости (упрощенный)
        local oldX, oldZ = aircraft.x, aircraft.z
        os.sleep(0.1)
        local success, newX, _, newZ = pcall(gps.locate, 2)
        if success and newX then
            local dx = newX - oldX
            local dz = newZ - oldZ
            aircraft.speed = math.sqrt(dx * dx + dz * dz) * 10
        end
    end
end

local function simulateAircraftMovement()
    -- Симуляция движения для демонстрации
    aircraft.roll = aircraft.roll + 0.02
    aircraft.pitch = math.sin(os.clock() * 0.5) * 0.3
    aircraft.yaw = aircraft.yaw + 0.01
    
    if aircraft.yaw > math.pi * 2 then
        aircraft.yaw = 0
    end
end

local function clearScreen()
    glassScreen.setBackground(0x000000)
    glassScreen.fill(1, 1, config.width, config.height)
end

local function initializeDisplay()
    print("Инициализация Glass Screen...")
    glassScreen.setResolution(config.width, config.height)
    glassScreen.setPrecise(true)
    clearScreen()
    print("Дисплей готов к работе!")
end

-- Основной цикл отображения
local function mainDisplayLoop()
    initializeDisplay()
    
    while true do
        clearScreen()
        
        -- Обновление данных
        updateGPSData()
        simulateAircraftMovement() -- Для демо, можно убрать
        
        -- Отрисовка
        drawArtificialHorizon()
        
        -- Информационная панель
        glassScreen.setBackground(0x333333)
        glassScreen.setForeground(0xFFFFFF)
        glassScreen.fill(1, config.height - 3, config.width, config.height)
        glassScreen.set(2, config.height - 2, "Void Power Aircraft Display v1.0")
        glassScreen.set(2, config.height - 1, "Press 'Q' to quit")
        
        os.sleep(config.refreshRate)
        
        -- Проверка выхода
        local eventData = {event.pull(0, "key_down")}
        if #eventData > 0 and eventData[4] == 16 then -- Q
            break
        end
    end
    
    clearScreen()
    glassScreen.setBackground(0x000000)
    glassScreen.setForeground(0xFFFFFF)
    glassScreen.set(1, 1, "Display terminated")
end

-- Запуск программы
local function main()
    print("=== Void Power Aircraft Position Display ===")
    print("Компоненты найдены:")
    print("- Glass Screen: " .. tostring(glassScreen ~= nil))
    print("- GPS: " .. tostring(gps ~= nil))
    
    if glassScreen and gps then
        print("Запуск дисплея через 3 секунды...")
        os.sleep(3)
        mainDisplayLoop()
    else
        print("Ошибка: Не все компоненты доступны!")
    end
end

-- Автозапуск
main()
