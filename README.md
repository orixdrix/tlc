<?xml version='1.0' encoding='utf-8'?>
<CheatTable CheatEngineTableVersion="45">
  <CheatEntries>
    <CheatEntry>
      <ID>1</ID>
      <Description>"Подключиться к игре  •  The Last Caretaker 0.11.0.655540  ·  r4"</Description>
      <Options moHideChildren="1" />
      <VariableType>Auto Assembler Script</VariableType>
      <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
assert(TLC11,'Разреши выполнение Lua при открытии таблицы.'); TLC11.attach()
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.shutdown(false) end
{$asm}
</AssemblerScript>
      <Color>BC6529</Color>
      <CheatEntries>
        <CheatEntry>
          <ID>100</ID>
          <Description>"Персонаж"</Description>
          <GroupHeader>1</GroupHeader>
          <Color>AB7130</Color>
          <CheatEntries>
            <CheatEntry>
              <ID>101</ID>
              <Description>"Не получать урон  [Num 1]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('invincible',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('invincible',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>97</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>102</ID>
              <Description>"Восстанавливать здоровье до максимума  [Num 2]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('health',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('health',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>98</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>103</ID>
              <Description>"Поддерживать полный заряд батареи  [Num 3]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('battery',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('battery',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>99</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>107</ID>
              <Description>"Лимит веса рюкзака 100 000  [Num 6]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('weight',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('weight',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>102</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>112</ID>
              <Description>"Холод не замедляет передвижение"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('cold',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('cold',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>106</ID>
              <Description>"Без расхода патронов при обычном выстреле (включая NPC)  [Num 5]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('ammo',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('ammo',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>101</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>115</ID>
              <Description>"Приостановить отсчёт выживаемости Human Seed"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('seedCountdown',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('seedCountdown',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>201</ID>
              <Description>"Изменить параметр персонажа…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'playerEditor')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
          </CheatEntries>
        </CheatEntry>
        <CheatEntry>
          <ID>200</ID>
          <Description>"Передвижение и транспорт"</Description>
          <GroupHeader>1</GroupHeader>
          <Color>AB7130</Color>
          <CheatEntries>
            <CheatEntry>
              <ID>202</ID>
              <Description>"Множитель скорости персонажа"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('speed',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('speed',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>203</ID>
              <Description>"Задать множитель скорости (по умолчанию ×2)…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'speedValue')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>104</ID>
              <Description>"Подъём при удержании пробела вне транспорта и режима полёта"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('float',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('float',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>206</ID>
              <Description>"Задать скорость подъёма (по умолчанию 600 см/с)…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'floatValue')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>118</ID>
              <Description>"Полёт сквозь стены · пробел вверх, Ctrl вниз  [Num 4]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('noclip',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('noclip',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>100</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>119</ID>
              <Description>"Задать скорость полёта сквозь стены…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'noclipValue')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>209</ID>
              <Description>"Множитель тяги гребного винта за штурвалом"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('boatSpeed',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('boatSpeed',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>210</ID>
              <Description>"Задать множитель тяги (по умолчанию ×2)…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'boatValue')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>111</ID>
              <Description>"Корпус лодки · защита от прямого урона и столкновений"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('boatProtect',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('boatProtect',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>811</ID>
              <Description>"Восстановить прочность корпуса своей лодки…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'boatRepair')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
          </CheatEntries>
        </CheatEntry>
        <CheatEntry>
          <ID>300</ID>
          <Description>"Инвентарь"</Description>
          <GroupHeader>1</GroupHeader>
          <Color>AB7130</Color>
          <CheatEntries>
            <CheatEntry>
              <ID>301</ID>
              <Description>"Изменить количество в существующей ячейке…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'inventory')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
          </CheatEntries>
        </CheatEntry>
        <CheatEntry>
          <ID>400</ID>
          <Description>"Крафт и строительство"</Description>
          <GroupHeader>1</GroupHeader>
          <Color>AB7130</Color>
          <CheatEntries>
            <CheatEntry>
              <ID>113</ID>
              <Description>"Отключить расход ресурсов у модулей (глобально)  [Num 0]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('noresources',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('noresources',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>96</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>401</ID>
              <Description>"Крафт и ремонт без списания материалов  [Num 7]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('materials',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('materials',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>103</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>402</ID>
              <Description>"Ускорить новые задания крафта  [Num 8]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('fast',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('fast',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>104</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>802</ID>
              <Description>"Мгновенное возведение конструкций игрока без затрат"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('instantBuild',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('instantBuild',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>803</ID>
              <Description>"Ускорить разбор и ремонт при удержании кнопки"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('tools',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('tools',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>403</ID>
              <Description>"Крафт без расхода электричества"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('craftPower',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('craftPower',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
          </CheatEntries>
        </CheatEntry>
        <CheatEntry>
          <ID>500</ID>
          <Description>"Мир и погода"</Description>
          <GroupHeader>1</GroupHeader>
          <Color>AB7130</Color>
          <CheatEntries>
            <CheatEntry>
              <ID>501</ID>
              <Description>"Всегда полдень  [Num 9]"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('noon',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('noon',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
              <Hotkeys>
                <Hotkey>
                  <Action>Toggle Activation</Action>
                  <Keys>
                    <Key>105</Key>
                  </Keys>
                  <ID>0</ID>
                </Hotkey>
              </Hotkeys>
            </CheatEntry>
            <CheatEntry>
              <ID>504</ID>
              <Description>"Зафиксировать выбранный час"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('time',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('time',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>505</ID>
              <Description>"Задать час суток…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'timeValue')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>506</ID>
              <Description>"Изменить скорость игрового времени"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('gametime',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('gametime',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>507</ID>
              <Description>"Задать множитель времени (по умолчанию ×2)…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'scaleValue')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>503</ID>
              <Description>"Зафиксировать климат"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('weather',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('weather',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>502</ID>
              <Description>"Выбрать один из 20 климатических пресетов…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'preset')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>510</ID>
              <Description>"Зафиксировать ветер"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('wind',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('wind',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>511</ID>
              <Description>"Задать скорость ветра, км/ч…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'windValue')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>512</ID>
              <Description>"Задать направление ветра, °…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'dirValue')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>513</ID>
              <Description>"Убрать туман в игровом окне, включая вид под водой"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.toggle('clearWater',true)
{$asm}
[DISABLE]
{$lua}
if syntaxcheck then return end
if TLC11 then TLC11.toggle('clearWater',false) end
{$asm}
</AssemblerScript>
              <Color>41723B</Color>
            </CheatEntry>
          </CheatEntries>
        </CheatEntry>
        <CheatEntry>
          <ID>9000</ID>
          <Description>"Служебные команды"</Description>
          <GroupHeader>1</GroupHeader>
          <Color>AB7130</Color>
          <CheatEntries>
            <CheatEntry>
              <ID>9002</ID>
              <Description>"Переключить компактный вид Cheat Engine"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'compact')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
            <CheatEntry>
              <ID>9901</ID>
              <Description>"Проверить подключение и адреса крафта…"</Description>
              <VariableType>Auto Assembler Script</VariableType>
              <AssemblerScript>[ENABLE]
{$lua}
if syntaxcheck then return end
TLC11.once(memrec,'diagnostics')
{$asm}
[DISABLE]
</AssemblerScript>
              <Color>986136</Color>
            </CheatEntry>
          </CheatEntries>
        </CheatEntry>
      </CheatEntries>
    </CheatEntry>
  </CheatEntries>
  <UserdefinedSymbols />
  <Comments>The Last Caretaker · 0.11.0.655540 · профиль одиночной игры
Адаптация таблицы 0Garad0 / FOX_BLACK. Русские названия предметов взяты из исходной таблицы.
1. Загрузи мир и открой этот файл в 64-разрядном Cheat Engine 7.7. Разреши Lua.
2. Отметь «Подключиться к игре», раскрой нужный раздел. Без подключения игровые изменения не выполняются.
3. Сними верхнюю галочку перед закрытием Cheat Engine или сменой игры. Одноразовые правки количества, здоровья и прочности отключение не отменяет. Сохрани отдельный слот для теста.
4. Num 0–9 относятся к цифровому блоку. Num 5 не распространяется на запас боеприпасов и гранаты. Климатические пресеты не меняют физику волн.
5. Если функция недоступна на транспорте или после загрузки мира, выйди из транспорта и включи её снова. Полный список ограничений приведён в отчёте сверки.

Версия r4 · Исправление пункта 803. Начни разбор или ремонт как обычно и удерживай кнопку до выполнения действия. Ускоряется время удержания на выбранной цели. Длительность самой операции остаётся штатной. В диагностике виден счётчик срабатываний. При переходе со старой версии сначала выключи все её функции.
Пункт 403 учитывает расход в рабочем цикле станка. После смены судна снова включи множитель тяги. При полёте сквозь стены вертикальным движением управляет режим полёта. Команда диагностики проверяет готовность, а не факт завершения действия.
В r4 пункты 401 и 402 распознают собственный формат правок, сохранившихся в памяти игры. При первом включении таблица берёт эти правки под управление. При выключении возвращает исходное состояние. Не держи одновременно активными две таблицы для одной игры.</Comments>
  <LuaScript>-- Single-player profile. Uses only the named game process and CE's x64 Lua runtime.
local legacy=rawget(_G,'TLC');if legacy and legacy.EXE and legacy.TAG=='TLC' then error('Закрой прежнюю версию таблицы, отключив её функции. Для перехода удобнее открыть новый сеанс Cheat Engine.',0) end
local previous=rawget(_G,'TLC11')
if previous and previous.shutdown then assert(previous.shutdown(true),'Сначала выключи предыдущую таблицу.') end
local TLC={pid=nil,base=nil,active={},settings={speed=2,float=600,noclip=600,boatSpeed=2,time=12,gametime=2,wind=0,windDir=0},oneShots={},ids={},routes={}}
_G.TLC11=TLC
local exe='VoyageSteam-Win64-Shipping.exe'
function TLC.sameGame()
 return TLC.pid and getOpenedProcessID()==TLC.pid and getAddressSafe(exe)==TLC.base and TLC.U.go and readQword(TLC.U.go)==TLC.identity
end
local function message(s) print('[The Last Caretaker] '..tostring(s)) end
TLC.log=message
function TLC.need()
 assert(TLC.sameGame(),'Сначала включи «Подключиться к игре».')
end
function TLC.pick(title,values)
 if #values==0 then return end
 local sl=createStringList();for _,v in ipairs(values) do sl.add(v) end
 local ok,i=pcall(showSelectionList,title,'Выбери строку и нажми OK.',sl,false);sl.destroy()
 if not ok then error(i,0) end
 return i and i&gt;=0 and i+1 or nil
end
function TLC.number(title,caption,value,min,max,integer)
 local a=inputQuery(title,caption,tostring(value));if not a then return end
 local n=tonumber((a:gsub(',','.'))); assert(n and n==n and n&gt;=min and n&lt;=max and (not integer or n%1==0),'Допустимый диапазон: '..min..'–'..max)
 return n
end
-- Read-only UE reflection for the installed Voyage build. Call initUE after PE identification.
do
local U={}
TLC.U=U
local function ptr(a) return math.type(a)=='integer' and a&gt;=0x10000 and a&lt;=0x00007FFFFFFFFFFF and a%8==0 end
local function q(a) return a and a&gt;=0x10000 and readQword(a) or nil end
local function u(a) local n=a and a&gt;=0x10000 and readInteger(a); if type(n)=='number' then return n&amp;0xffffffff end end
local function h(a) local n=a and a&gt;=0x10000 and readSmallInteger(a); if type(n)=='number' then return n&amp;0xffff end end
local slots={Class=0xBEE8670,Engine=0xBF2A7E0,World=0xBF6F740,GameInstance=0xBF417D0,GameViewportClient=0xBF41750,KismetSystemLibrary=0xBF47088,
VoyageInventoryWeightLimitedComponent=0xC0ECD68,VoyageBaseCharacter=0xC0E4250,VoyageCharacter=0xC0E73B8,VoyageCharacterMovementComponent=0xC0E7598,VoyageModuleComponent=0xC0EF6A8,VoyageFabricatorComponent=0xC0EA100,VoyageLevelScriptActor=0xC0ED458,VoyageMiscBlueprintFunctionLibrary=0xC0EF3A8,VoyagePlayerController=0xC0F58C8,VoyagePlayerState=0xC0F48F0,VoyageSurvivalComponent=0xC0FABC8,VoyageWeaponBallistic=0xC0FAEB0}
function TLC.resetUE()
 U.go=nil;U.ge=nil;U.gn=nil;U.base=nil;U.names={};U.classes={};U.props={};U.links={}
end
TLC.resetUE()
function U.name(id)
 if type(id)~='number' or not U.gn then return '?' end
 id=id&amp;0xffffffff; if (id&gt;&gt;16)&gt;8191 then return '?' end
 local cached=U.names[id]; if cached then return cached end
 local block=q(U.gn+16+(id&gt;&gt;16)*8); if not ptr(block) then return '?' end
 local a=block+(id&amp;65535)*2;local hdr=h(a);if not hdr then return '?' end
 local n=hdr&gt;&gt;6;if n&lt;1 or n&gt;1023 then return '?' end
 local wide=(hdr&amp;1)~=0; local bytes=readBytes(a+2,n*(wide and 2 or 1),true)
 if type(bytes)~='table' or #bytes~=n*(wide and 2 or 1) then return '?' end
 local s
 if not wide then s=string.char(table.unpack(bytes))
 else
  local t={};local j=1
  while j&lt;=#bytes do
   local c=bytes[j]+256*bytes[j+1];j=j+2
   if c&gt;=0xd800 and c&lt;=0xdbff and j&lt;#bytes then local d=bytes[j]+256*bytes[j+1];if d&gt;=0xdc00 and d&lt;=0xdfff then c=0x10000+((c-0xd800)&lt;&lt;10)+d-0xdc00;j=j+2 else c=0xfffd end
   elseif c&gt;=0xd800 and c&lt;=0xdfff then c=0xfffd end
   t[#t+1]=utf8.char(c)
  end
  s=table.concat(t)
 end
 U.names[id]=s;return s
end
function U.n(o)
 if not ptr(o) then return '?' end
 local s=U.name(u(o+0x18));local no=u(o+0x1c) or 0
 return no&gt;0 and (s..'_'..(no-1)) or s
end
function U.c(o) return ptr(o) and U.n(q(o+16)) or '?' end
local function count()
 if not U.go then return end
 local n=u(U.go+8);local chunks=q(U.go)
 if n and n&gt;=16 and n&lt;=4000000 and ptr(chunks) then return n,chunks end
end
function U.at(index)
 local n,chunks=count(); if not n or type(index)~='number' or index&lt;0 or index&gt;=n then return end
 local ch=q(chunks+(index//65536)*8);if not ptr(ch) then return end
 local entry=ch+(index%65536)*24;local o=q(entry+8)
 if ptr(o) then return o,entry end
end
function TLC.valid(o)
 if not ptr(o) or not U.go then return false end
 local i=u(o+12);local obj,entry=U.at(i);if not entry or obj~=o then return false end
 local f,flags=u(o+8),u(entry+4);if not f or not flags then return false end
 return (f&amp;0x18010)==0 and (flags&amp;0x10200000)==0,entry
end
function U.isA(o,name)
 if not TLC.valid(o) then return false end
 local c=q(o+16)
 for _=1,64 do if not ptr(c) then break end;if U.n(c)==name then return true end;c=q(c+0x40) end
 return false
end
-- Walk a finite snapshot. Stop early if callback(object,index,item) returns true.
function U.each(fn,limit)
 local n,chunks=count();if not n then return end;n=math.min(n,limit or n)
 local function from8(t,k)
  local v=0;for i=7,0,-1 do v=(v&lt;&lt;8)|t[k+i] end;return v
 end
 local index=0
 while index&lt;n do
  local ch=q(chunks+(index//65536)*8);local run=math.min(256,n-index,65536-index%65536)
  if ptr(ch) then
   local first=ch+(index%65536)*24;local bytes=readBytes(first,run*24,true)
   if type(bytes)=='table' and #bytes==run*24 then
    for i=0,run-1 do
     local k=i*24+1;local f=(bytes[k+4]|(bytes[k+5]&lt;&lt;8)|(bytes[k+6]&lt;&lt;16)|(bytes[k+7]&lt;&lt;24));local o=from8(bytes,k+8)
     if ptr(o) and (f&amp;0x10200000)==0 and fn(o,index+i,first+24*i) then return o end
    end
   end
  end
  index=index+run
 end
end
function TLC.refClass(name)
 if not U.base then return end
 local function correct(o)return TLC.valid(o) and U.n(o)==name and U.c(o)=='Class' end
 local c=U.classes[name]; if correct(c) then return c end
 c=slots[name] and q(U.base+slots[name]); if correct(c) then U.classes[name]=c;return c end
 local meta=q(U.base+slots.Class);if not TLC.valid(meta) or U.n(meta)~='Class' then return end
 -- Native Class registrations occupy the early object slots in this build.
 c=U.each(function(o)return q(o+16)==meta and U.n(o)==name and correct(o) end,65536)
 if c then U.classes[name]=c end;return c
end
local function refFieldOfClass(c,name)
 if not ptr(c) then return end
 local cache=U.props[c];if cache and cache[name] then return table.unpack(cache[name]) end
 for _=1,64 do
  if not ptr(c) then break end
  local start=c;local props=U.props[c]
  if not props then
   if not TLC.valid(c) then break end
   props={};local f=q(c+0x50);local seen={}
   for j=1,2048 do
    if not ptr(f) or seen[f] then break end;seen[f]=true
    local fname=U.name(u(f+0x20));local off=u(f+0x44);local size=u(f+0x34)
    if fname~='?' and off and off&lt;0x100000 and size and size&gt;=1 and size&lt;=0x100000 then
     local ft=q(f+8);props[fname]={off,size,f,ptr(ft) and U.name(u(ft+8)) or '?'}
    end
    f=q(f+0x18)
   end
   U.props[start]=props
  end
  if props[name] then return table.unpack(props[name]) end
  c=q(c+0x40)
 end
end
function TLC.refOffset(o,name)
 if not TLC.valid(o) then return end
 local c=q(o+16);local k=U.links[c];if k and k[name] then return table.unpack(k[name]) end
 local off,size,f,ty=refFieldOfClass(c,name);if off then
  k=k or {};U.links[c]=k;k[name]={off,size,f,ty};return off,size,f,ty
 end
end
local function objField(o,name,target)
 local off,size,_,ty=TLC.refOffset(o,name)
 if off and size==8 and ty=='ObjectProperty' then local v=q(o+off);if TLC.valid(v) and (not target or U.isA(v,target)) then return v end end
end
function TLC.world()
 local e=U.ge and q(U.ge);local vp=objField(e,'GameViewport','GameViewportClient');return objField(vp,'World','World')
end
function TLC.playerController(required)
 local gi=objField(TLC.world(),'OwningGameInstance','GameInstance')
 local off,sz,_,ty=TLC.refOffset(gi,'LocalPlayers')
 if off and sz==16 and ty=='ArrayProperty' then
  local a=gi+off;local arr=q(a);local n=u(a+8);local cap=u(a+12)
  if ptr(arr) and n and cap and n&gt;=1 and n&lt;=cap and cap&lt;=64 then
   local pc=objField(q(arr),'PlayerController','VoyagePlayerController');if pc then return pc end
  end
 end
 if required then error('Контроллер игрока недоступен. Загрузите мир.',0) end
end
function TLC.controlledPawn(required)
 local pc=TLC.playerController(false);local p=objField(pc,'AcknowledgedPawn','Pawn')
 if p then return p end;if required then error('Персонаж пока недоступен. Загрузите мир.',0) end
end
function TLC.player(required)
 local p=TLC.controlledPawn(false)
 if U.isA(p,'VoyageCharacter') then return p end
 if U.isA(p,'VoyageVehiclePawn') then local d=objField(p,'Driver','VoyageCharacter');if d then return d end end
 if required then error('Персонаж недоступен. Загрузите мир или выйдите из транспорта.',0) end
end
function TLC.initUE(base)
 TLC.resetUE()
 local ok,err=pcall(function()
  assert(ptr(base),'Модуль игры не найден.')
  local anchors={{'go',0x109A084,0xBEED540,{0x48,0x8D,0x0D}},{'gn',0x149E587,0xBE1F480,{0x4C,0x8D,0x3D}},{'ge',0x2B43422,0xBF73060,{0x48,0x8B,0x0D}}}
  for _,a in ipairs(anchors) do
   local site=base+a[2];local op=readBytes(site,3,true);local d=u(site+3)
   assert(op and d and op[1]==a[4][1] and op[2]==a[4][2] and op[3]==a[4][3],'Не совпала инструкция UE: '..a[1])
   if d&gt;=0x80000000 then d=d-0x100000000 end
   local target=site+7+d;assert(target==base+a[3],'Не совпал адрес UE: '..a[1]);U[a[1]]=target
  end
  U.base=base
  assert(U.name(0)=='None','Не удалось подтвердить таблицу имён UE.')
  local n=count();assert(n,'Некорректный массив объектов UE.')
  local good=0
  for i=0,63 do local obj=U.at(i);if TLC.valid(obj) and u(obj+12)==i and U.n(obj)~='?' then good=good+1 end end
  assert(good&gt;=8 and U.n(U.at(0))=='/Script/CoreUObject','Не удалось подтвердить структуру объектов UE.')
  local engine=q(U.ge);assert(U.isA(engine,'Engine'),'Движок ещё не готов. Дождитесь главного меню.')
 end)
 if not ok then TLC.resetUE();error(err,0) end
 return true
end
end

-- Direct player properties for The Last Caretaker 0.11.0.655540.
-- Called only after the parent has verified the executable and Unreal globals.
do
local P={active={}}
TLC.P11=P
local finite=function(x) return type(x)=='number' and x==x and math.abs(x)&lt;1e12 end
local function number(x,lo,hi) assert(finite(x) and x&gt;=lo and x&lt;=hi,'Значение вне допустимого диапазона'); return x end
local function field(o,name,off,size)
  local v,s=TLC.refOffset(o,name)
  assert(v==off and s==size,'Изменилось поле игры: '..name)
  return o+v
end
local compDef={
 mv={'CharacterMovement',0x330,'VoyageCharacterMovementComponent'},
 sv={'SurvivalComponent',0x6a8,'VoyageSurvivalComponent'},
 mo={'PlayerModuleComponent',0x6d8,'VoyageModuleComponent'},
 iv={'WeightInventory',0x6c8,'VoyageInventoryWeightLimitedComponent'}}
local function component(p,k)
 local d=compDef[k];local c=readQword(field(p,d[1],d[2],8))
 assert(c and TLC.valid(c) and TLC.U.isA(c,d[3]),'Компонент персонажа недоступен: '..d[1]); return c
end
local function map(a,stride,cb,limit)
 local ptr=readQword(a);local count=readInteger(a+8);local cap=readInteger(a+12)
 local bits=readInteger(a+0x28); local capbits=readInteger(a+0x2c)
 assert(count and cap and bits and capbits and count&gt;=0 and count&lt;=limit and count&lt;=cap and count&lt;=bits and bits&lt;=capbits and (count==0 or (ptr and ptr&gt;=65536)),'Некорректная таблица значений игры')
 if count==0 then return end
 local bitmap=readQword(a+0x20)
 if not bitmap or bitmap==0 then assert(bits&lt;=128);bitmap=a+0x10 end
 for j=0,count-1 do
  local mask=readInteger(bitmap+(j//32)*4);assert(mask,'Не удалось прочитать карту занятых ячеек')
  if mask &amp; (1&lt;&lt;(j%32))~=0 then cb(ptr+j*stride) end
 end
end
local function stat(c,id)
 local addr=nil;local hi,lo
 map(field(c,'SurvivalAttributes',0x248,80),0x98,function(a)
  if readBytes(a,1)==id then
   assert(not addr and readBytes(a+12,1)==id,'Несовпадение типа атрибута')
   addr=a+8;lo=readFloat(a+16);hi=readFloat(a+20)
   assert(finite(lo) and finite(hi) and lo&lt;=hi and finite(readFloat(addr)),'Атрибут повреждён')
  end
 end,256)
 assert(addr,'Атрибут недоступен для текущего персонажа')
 return addr,lo,hi
end
local function battery(c)
 local cfg=field(c,'ConfigData',0x110,0x110)
 assert(readBytes(cfg,1)==0,'У модуля другой тип ресурса')
 local hi=readDouble(cfg+0x38);assert(finite(hi) and hi&gt;0 and hi&lt;1e10,'Ёмкость батареи недоступна')
 -- Equipment capacity adjustments, verified next to ModuleWidgets on this build.
 local extra=field(c,'ModuleWidgets',0x998,16)+16
 map(extra,32,function(a)
  if readBytes(a+8,1)==0 then
    local v=readDouble(a+16);assert(finite(v) and math.abs(v)&lt;1e10,'Неизвестный бонус ёмкости');hi=hi+v
  end
 end,1024)
 assert(hi&gt;0 and hi&lt;1e10)
 local addr
 map(field(c,'Resources',0x920,80),24,function(a)
  if readBytes(a,1)==0 then assert(not addr,'Повторный ресурс батареи');addr=a+8 end
 end,256)
 assert(addr and finite(readDouble(addr)),'Заряд батареи недоступен')
 return addr,0,hi
end
local motion={
 walk={'MaxWalkSpeed',0x288,'Скорость ходьбы',0,20000},crouch={'MaxWalkSpeedCrouched',0x28c,'Скорость ходьбы сидя',0,20000},
 swim={'MaxSwimSpeed',0x290,'Скорость плавания',0,20000}, fly={'MaxFlySpeed',0x294,'Скорость полёта',0,20000},
 climb={'MaxClimbSpeed',0x100c,'Скорость на лестнице',0,20000}, jump={'JumpZVelocity',0x1b0,'Скорость прыжка',0,10000},
 gravity={'GravityScale',0x1a8,'Множитель гравитации',0,10}, sprint={'MaxWalkSprintSpeedMultiplier',0x101c,'Множитель спринта',0.01,30}}
local speedKeys={'walk','crouch','swim','fly','climb'}
local movementBase={walk=0x1194,crouch=0x1198,swim=0x119C,fly=0x11A0}
local speedSites={
 {0x5EF2989,'F30F10B19C1100000F2978D8F30F10B994110000440F2940C8F3440F108198110000440F2948B8F3440F1089A0110000'},
 {0x5EF2B62,'F30F1183880200000F28C2F30F59C6410F2873F0F3410F59D1450F284BC0F30F118390020000F30F118B8C020000F30F119394020000'}
}
local function speedInput(o,k)
 for _,x in ipairs(speedSites) do
  local bytes=readBytes(TLC.U.base+x[1],#x[2]//2,true)
  assert(bytes and #bytes==#x[2]//2,'Не читается расчёт скорости.')
  for i,b in ipairs(bytes) do assert(b==tonumber(x[2]:sub(i*2-1,i*2),16),'Изменился расчёт скорости персонажа.') end
 end
 local a=o+movementBase[k]
 number(readFloat(a),0,10000000)
 return a
end
local types={health='sv',temperature='sv',battery='mo',weight='iv',speed='mv',float='mv'}
local function id(o)
 local ok,entry=TLC.valid(o); assert(ok and entry,'Объект больше недоступен')
 return {o,readInteger(o+12),readInteger(entry+16),readQword(o+16),readInteger(o+24),readInteger(o+28)}
end
local function same(t,o)
 if t[1]~=o then return false end;local ok,e=TLC.valid(o)
 return ok and e and readInteger(o+12)==t[2] and readInteger(e+16)==t[3] and readQword(o+16)==t[4] and readInteger(o+24)==t[5] and readInteger(o+28)==t[6]
end
local function context(key)
 local p=TLC.player(true);local k=assert(types[key] or (motion[key] and 'mv'),'Неизвестное поле')
 local c=component(p,k);return p,c
end
local function locate(key,c)
 if key=='health' or key=='temperature' then return stat(c,key=='health' and 8 or 1) end
 if key=='battery' then return battery(c) end
 if key=='weight' then return field(c,'MaxWeightLimit',0x548,4),0.01,10000000 end
 local d=assert(motion[key]);local a=field(c,d[1],d[2],4)
 if movementBase[key] then a=speedInput(c,key) end
 return a,d[4],d[5]
end
local function readV(k,a) return (k=='battery' and readDouble or readFloat)(a) end
local function writeV(k,a,v)
 local expected=k=='battery' and v or string.unpack('&lt;f',string.pack('&lt;f',v))
 assert((k=='battery' and writeDouble or writeFloat)(a,expected),'Не удалось изменить значение')
 local observed=readV(k,a)
 assert(finite(observed) and observed==expected,'Игра не подтвердила значение параметра персонажа.')
 return observed
end
function P.rows()
 local out={}
 for _,k in ipairs({'health','temperature','battery','weight','walk','crouch','swim','fly','climb','jump','gravity','sprint'}) do
  local ok,value,lo,hi=pcall(P.read,k)
  if ok then out[#out+1]={key=k,label=motion[k] and (movementBase[k] and (motion[k][3]..' · базовая') or motion[k][3]) or ({health='Здоровье',temperature='Температура',battery='Заряд батареи',weight='Лимит веса рюкзака'})[k],value=value,min=lo,max=hi} end
 end
 return out
end
function P.read(key)
 local _,c=context(key);local a,lo,hi=locate(key,c);local v=readV(key,a);assert(finite(v));return v,lo,hi
end
function P.set(key,v)
 assert(not P.active[key] and not (P.active.speed and (key=='walk' or key=='swim' or key=='crouch' or key=='fly' or key=='climb')),'Сначала выключите модификатор этого параметра')
 local _,c=context(key);local a,lo,hi=locate(key,c);v=number(tonumber(v),lo,hi)
 return writeV(key,a,v)
end
local function sessionOK(st)
 return st.pid==getOpenedProcessID() and same(st.w,TLC.world()) and same(st.p,TLC.player(false)) and same(st.c,component(st.p[1],types[st.key]))
end
local function apply(st,mult)
 local k,c=st.key,st.c[1]
 if k=='health' or k=='battery' then
  local a,_,hi=locate(k,c);local now=readV(k,a);assert(finite(now))
  if now&lt;hi and (k~='health' or readBytes(field(c,'bIsDead',0x298,1),1)==0) then writeV(k,a,hi) end
 elseif k=='float' then
  number(mult or 600,1,10000);local a=field(c,'Velocity',0xd8,24)+16
  if not P.active.noclip and TLC.controlledPawn(false)==st.p[1] and getForegroundProcess()==st.pid and isKeyPressed(0x20) then
   assert(writeDouble(a,mult or 600),'Не удалось изменить скорость подъёма.')
  end
 else
  local multiplier=k=='speed' and number(mult or 2,0.05,20) or nil
  for _,v in ipairs(st.values) do
   local target=k=='weight' and math.max(100000,v.old) or v.old*multiplier
   assert(finite(target));local current=readFloat(v.a);assert(finite(current))
   target=string.unpack('&lt;f',string.pack('&lt;f',target));v.last=target
   if current~=target then assert(writeFloat(v.a,target),'Запись модификатора не удалась') end
   assert(readFloat(v.a)==target,'Не удалось подтвердить значение')
  end
 end
end
-- Restoration follows the captured actor and component through their owner/outer links.
-- Possession can change while the original player is still loaded in the same world.
local function restoreContext(st)
 if getOpenedProcessID()~=st.pid then return false end
 if not same(st.w,st.w[1]) or not same(st.p,st.p[1]) or not same(st.c,st.c[1]) then return false end
 local p,c=st.p[1],st.c[1]
 local chain=st.outer
 if not chain or not same(chain,readQword(p+0x20)) or readQword(chain[1]+0x20)~=st.w[1] then return false end
 local d=compDef[types[st.key]]
 if readQword(p+d[2])~=c or readQword(c+0xa8)~=p or readQword(c+0x20)~=p then return false end
 return true
end
function P.stop(key)
 local st=P.active[key];if not st then return end
 st.stopping=true
 if #st.values==0 then P.active[key]=nil;return end
 -- Only discard on a confirmed target change. Unreadable state may be transient.
 if getOpenedProcessID()~=st.pid then P.active[key]=nil;return end
 local function readable(t)
  assert(readInteger(t[1]+12)~=nil and readQword(t[1]+16)~=nil and readInteger(t[1]+24)~=nil,'Не удалось проверить владельца. Повторите выключение')
 end
 -- If UE's object slot was reused/unloaded, its indexed entry is different even if
 -- the old object address has become unreadable. It is then safe to forget it.
 local function present(t)
  if not t then return false end
  local index=t[2];local found,e=TLC.U.at(index)
  if not found or found~=t[1] then return false end
  assert(e and readInteger(e+16)~=nil,'Не удалось проверить время жизни объекта')
  readable(t);return true
 end
 if not present(st.w) or not present(st.p) or not present(st.c) or not present(st.outer) or not restoreContext(st) then P.active[key]=nil;return end
 st.stopping=true
 for _,v in ipairs(st.values) do
  if not v.done then
   if v.last~=nil then
    local current=readFloat(v.a);assert(current~=nil,'Не удалось прочитать значение. Повторите выключение')
    if current==v.last and current~=v.old then
     assert(writeFloat(v.a,v.old) and readFloat(v.a)==v.old,'Не удалось восстановить параметр. Повторите выключение')
    end
   end
   v.done=true
  end
 end
 P.active[key]=nil
end
function P.start(key,mult)
 assert(key=='health' or key=='battery' or key=='weight' or key=='speed' or key=='float','Неизвестный модификатор')
 if P.active[key] then if P.active[key].stopping then P.stop(key) else return end end
 local p,c=context(key);local st={key=key,pid=getOpenedProcessID(),w=id(TLC.world()),p=id(p),c=id(c),values={}}
 if key=='weight' or key=='speed' then
  local level=readQword(p+0x20);st.outer=id(level);assert(restoreContext(st),'Не удалось проверить владельца параметров')
  for _,k in ipairs(key=='weight' and {'weight'} or speedKeys) do
   local a=locate(k,c);local old=readFloat(a);number(old,0,10000000);st.values[#st.values+1]={a=a,old=old}
  end
 end
 P.active[key]=st
 local ok,why=pcall(apply,st,mult);if not ok then pcall(P.stop,key);error(why,0) end
end
function P.tick(key,mult)
 local st=P.active[key]; if not st then return end
 if st.stopping then return P.stop(key) end
 local ok,why=pcall(function() assert(sessionOK(st),'Персонаж или мир сменился. Включите пункт заново');apply(st,mult) end)
 if not ok then pcall(P.stop,key);error(why,0) end
end
end

-- The Last Caretaker 0.11.0.655540. Gameplay data and fixed, in-place changes.
-- Never writes to the executable on disk. No injected code or remote calls.
do
local C={active={}}
TLC11Craft=C
local exe='VoyageSteam-Win64-Shipping.exe'
local vars={
  instantBuild={name='Voyage.Building.PlayerInstantBuild',site=0x122799d,str=0xa73eb50,slot=0xc0fe6d8,w=4,v=1},
  invincible={name='Voyage.Character.PreventDamage',site=0x1228a8a,str=0xa746bd8,slot=0xc0feca8,w=1,v=1},
  cold={name='Voyage.Character.ColdImmunity',site=0x122b8dd,str=0xa7521e8,slot=0xc0ffc50,w=4,v=1},
  noresources={name='Voyage.ModuleSubsystem.Consume',site=0x12386ad,str=0xa7870e8,slot=0xc103550,w=4,v=0}
}
-- For a recognised process and build all sites are relative to its main module.
-- 'fast' changes the duration of newly queued jobs (including the separate queue calculations).
-- Only a valid recipe reaches these multiplications. Null/empty recipe paths are untouched.
local patches={
  fast={
    {0x5E1A2BE,'F3410F598F78010000','F30F100DF6AA3E0390'},
    {0x5E1AFAB,'F30F598278010000','F30F1005099E3E03'},{0x5E1AEE3,'F30F598978010000','F30F100DD19E3E03'},{0x5E1B44F,'F30F598178010000','F30F100565993E03'},
    {0x5E3CE4D,'F30F598178010000','F30F1005677F3C03'}
  },
  materials={
    {0x5E1C27A,'7D','EB'},
    {0x5E1C3E0,'405553','B001C3'},
    {0x5D9B130,'405553','B001C3'}
  },
  craftPower={
    {0x5E30291,'F30F5930','410F28F7'},
    {0x5E1AF6B,'F30F59827C010000','0F57C09090909090'},{0x5E1B3CF,'F30F59817C010000','0F57C09090909090'}
  }
}
local guards={
  fast={{0x5E3CE61,'F30F118364020000F30F118368020000'},{0x5E30A55,'F3410F1096A4010000F30F5CD7F3410F5FD7F3410F1196A4010000'},{0x5E1AED7,'480D18040000F3420F100C30'},{0x5E1B443,'480D18040000F3420F100408'},{0x9204DBC,'6F12833A'},{0x5E1A2B3,'480D18040000F30F100C08'},{0x5E1AFA0,'480D18040000F30F100408'},{0x5E3CE42,'480D18040000F30F100418'}},
  craftPower={{0x5E2FDE2,'450F57FFF30F5CC7410F2FC7'},{0x5E30272,'F682F801000008498D86640300007507498D8660030000F30F10B27C010000'},
    {0x5E30295,'EB04410F28F7BBFFFFFFFF'},{0x5E302D6,'410F2FF7BEFFFFFFFF0F86A2020000'},{0x5E1B3C3,'480D20040000F3420F100408'},{0x5E1AF60,'480D20040000F30F100408'}},
  materials={{0x5E1C277,'413BC1'},{0x5E1C27B,'1F4584FF7431488B13'},{0x5E1C3E3,'574154415541564157488DAC24F0FEFFFF4881EC10020000'},{0x5D9B133,'56574155488D6C24E04881EC20010000'}}
}
local function hex(a,n)
  local t=readBytes(a,n,true)
  if type(t)~='table' or #t~=n then return nil end
  local s={};for i=1,n do s[i]=('%02X'):format(t[i]) end;return table.concat(s)
end
local function changed(a,s)
  local b={};for x in s:gmatch('..') do b[#b+1]=tonumber(x,16) end
  writeBytes(a,b);assert(hex(a,#b)==s,'Не удалось записать или проверить значение')
end
local function same(a,s)
  assert(hex(a,#s//2)==s,'Значение игры изменилось по адресу '..('%X'):format(a)..'. Операция остановлена.')
end
local function module()
  local p=getOpenedProcessID();local b=getAddressSafe(exe)
  assert(p and p~=0 and b and getProcessIDFromProcessName(exe)==p,'Игра не подключена')
  local nt=readInteger(b+60);assert(nt and nt&gt;=64 and nt&lt;=0x1000,'Неизвестный исполняемый файл')
  assert(readInteger(b+nt+8)==0x6EA3F16C and readInteger(b+nt+0x50)==0xCDAB000,'Ожидалась установленная сборка 0.11.0.655540')
  return p,b
end
local function ingredients(k,b)
  local out={};local v=vars[k]
  if v then
    same(b+v.site,'4C8D05');same(b+v.site+7,'33D2488D0D')
    local function rel(x)local n=readInteger(x);if n&gt;=0x80000000 then n=n-0x100000000 end;return n end
    assert(v.site+7+rel(b+v.site+3)==v.str and v.site+16+rel(b+v.site+12)==v.slot,'Изменилось расположение настройки '..v.name)
    local name={};for i=1,#v.name do name[#name+1]=('%02X00'):format(v.name:byte(i)) end
    same(b+v.str,table.concat(name)..'0000')
    local a=readQword(b+v.slot+0x10);assert(a and a&gt;0x10000 and a&lt;0x800000000000 and a%v.w==0,'Настройка ещё не инициализирована')
    local rep=('%02X'):format(v.v)..string.rep('00',v.w-1)
    for i=0,1 do
      local addr=a+i*v.w;local was=hex(addr,v.w)
      assert(was==string.rep('00',v.w) or was=='01'..string.rep('00',v.w-1),'Недопустимое значение настройки '..v.name)
      out[#out+1]={a=addr,before=was,after=rep}
    end
  else
    assert(patches[k],'Неизвестная настройка')
    for _,g in ipairs(guards[k]) do same(b+g[1],g[2]) end
    for _,g in ipairs(patches[k]) do same(b+g[1],g[2]);out[#out+1]={a=b+g[1],before=g[2],after=g[3]} end
  end
  return out
end
local function damageState()
 local o=TLC.player(true);local ok,e=TLC.valid(o);assert(ok and e and TLC.U.isA(o,'VoyageCharacter'),'Персонаж недоступен.')
 local off,sz,desc,ty=TLC.refOffset(o,'bCanBeDamaged')
 assert(off==0x5a and sz==1 and ty=='BoolProperty' and hex(desc+0x70,4)=='01000404','Не удалось подтвердить флаг получения урона.')
 local v=assert(readBytes(o+off,1));local serial=assert(readInteger(e+16))
 return {o=o,e=e,serial=serial,cls=assert(readQword(o+16)),index=assert(readInteger(o+12)),addr=o+off,bit=v&amp;4}
end
local function owner(g)
 local addr=readQword(g.e+8);local serial=readInteger(g.e+16)
 assert(addr and serial,'Не удалось проверить персонажа. Повтори отключение.')
 if addr~=g.o or serial~=g.serial then return false end
 local f=assert(readInteger(g.e+4));local of=assert(readInteger(g.o+8))
 if f&amp;0x10200000~=0 or of&amp;0x18010~=0 then return false end
 return assert(readQword(g.o+16))==g.cls and assert(readInteger(g.o+12))==g.index
end
local function damageBit(g,off)
 if not owner(g) then assert(off,'Персонаж сменился. Включи защиту заново.');return end
 local desired=off and g.bit or 0
 local now=assert(readBytes(g.addr,1),'Не удалось прочитать флаг урона.')
 if now&amp;4~=desired then
  assert(writeBytes(g.addr,(now&amp;0xfb)|desired) and (assert(readBytes(g.addr,1))&amp;4)==desired,'Игра не подтвердила настройку защиты.')
 end
end
function C.watch()
 local s=C.active.invincible
 assert(s and s.guard and s.guard.o==TLC.player(false) and owner(s.guard),'Персонаж сменился. Включи защиту заново.')
 damageBit(s.guard,false)
end
-- Only these two byte profiles can be adopted after explicit activation.
-- An existing CE session may have left any complete site in its known ON state.
local function craftGuards(k,b)
 for _,g in ipairs(guards[k]) do same(b+g[1],g[2]) end
end
local function craftSnapshot(k,b)
 craftGuards(k,b)
 local rows,count={},0
 for _,g in ipairs(patches[k]) do
  local a=b+g[1];local cur=hex(a,#g[2]//2)
  assert(cur==g[2] or cur==g[3],
    ('Пункт %d · участок +%X отличается от обоих вариантов этой сборки. Запись отменена.'):format(TLC.ids[k],g[1]))
  if cur==g[3] then count=count+1 end
  rows[#rows+1]={a=a,before=g[2],after=g[3],observed=cur}
 end
 return rows,count
end
local function craftWrite(x,expected,nextValue)
 same(x.a,expected)
 if expected==nextValue then return end
 local function spaced(s) return (s:gsub('..','%0 '):sub(1,-2)) end
 local code=('assert(%X,%s)\n%X:\ndb %s'):format(x.a,spaced(expected),x.a,spaced(nextValue))
 local ok,err=autoAssemble(code)
 assert(ok,('Cheat Engine не применил изменение по адресу %X. %s'):format(x.a,tostring(err or '')))
 same(x.a,nextValue)
end
local function craftUndo(k,s)
 craftGuards(k,s.base)
 -- First validate every site, even when only part of a prior attempt is ours.
 craftSnapshot(k,s.base)
 for i=#s.rows,1,-1 do
  local x=s.rows[i];local cur=hex(x.a,#x.before//2)
  if cur~=x.before then craftWrite(x,x.after,x.before) end
 end
 for _,x in ipairs(s.rows) do same(x.a,x.before) end
 C.active[k]=nil
end
local function craftToggle(k,on)
 local p,b=module();local s=C.active[k]
 if s and (s.pid~=p or s.base~=b) then error('Сменился процесс игры. Переподключи таблицу.',0) end
 if not on then if s then craftUndo(k,s) end;return end
 if s and s.pending then craftUndo(k,s);s=nil end
 local rows,n=craftSnapshot(k,b)
 if s then assert(n==#rows,'Состояние изменилось. Выключи пункт и включи его снова.');return end
 local touched={}
 local ok,why=pcall(function()
  for _,x in ipairs(rows) do
   same(x.a,x.observed)
   if x.observed==x.before then
    touched[#touched+1]=x;craftWrite(x,x.before,x.after)
   end
  end
  for _,x in ipairs(rows) do same(x.a,x.after) end
 end)
 if not ok then
  -- Roll back only our writes; retain a retry record if the readback or rollback fails.
  local pending={}
  for i=#touched,1,-1 do
   local x=touched[i];local v=hex(x.a,#x.before//2)
   if v~=x.before then
    local undone=v==x.after and pcall(craftWrite,x,x.after,x.before)
    if not undone then pending[#pending+1]=x end
   end
  end
  if #pending&gt;0 then C.active[k]={pid=p,base=b,rows=pending,pending=true} end
  error(why,0)
 end
 C.active[k]={pid=p,base=b,rows=rows,inherited=n}
end
local function craftCheck(k)
 local p,b=module();local s=C.active[k];local rows,n=craftSnapshot(k,b)
 if s then
  assert(s.pid==p and s.base==b and not s.pending and n==#rows,'Состояние изменилось. Выключи пункт и включи заново.')
  return true,'включено'
 end
 if n==0 then return true,'готово' end
 if n==#rows then return true,'уже действует в игре · включи пункт для управления' end
 return true,('распознано %d из %d правок · включи пункт для завершения'):format(n,#rows)
end

function C.check(k)
  if k=='materials' or k=='fast' then return craftCheck(k) end
  if k=='tools' then return TLC.Tools803.check() end
  local p,b=module();local s=C.active[k]
  if s and s.pid==p and s.base==b then
    for _,x in ipairs(s.rows) do same(x.a,x.after) end
    if k=='invincible' then
     assert(s.guard and owner(s.guard) and s.guard.o==TLC.player(false) and (readBytes(s.guard.addr,1)&amp;4)==0,'Защита персонажа не подтверждена.')
    end
    return true
  end
  ingredients(k,b);if k=='invincible' then damageState() end;return true
end
function C.toggle(k,on)
  if k=='materials' or k=='fast' then return craftToggle(k,on) end
  if k=='tools' then return TLC.Tools803.toggle(on) end
  local s=C.active[k]
  if not on and not s then return end
  local p,b=module()
  if s and (s.pid~=p or s.base~=b) then C.active[k]=nil;s=nil end
  if not on then
    if not s then return end
    if vars[k] then
      local now=ingredients(k,b);for i,row in ipairs(now) do assert(row.a==s.rows[i].a,'Настройка была пересоздана игрой. Восстановление остановлено.') end
    end
    for _,x in ipairs(s.rows) do local v=hex(x.a,#x.before//2);assert(v==x.after or v==x.before,'Чужое изменение. Восстановление остановлено.') end
    if s.guard then damageBit(s.guard,true);s.guard=nil end
    for i=#s.rows,1,-1 do local x=s.rows[i];if hex(x.a,#x.before//2)~=x.before then changed(x.a,x.before) end end
    C.active[k]=nil;return
  end
  if s then C.check(k);return end
  local rows=ingredients(k,b)
  local state={pid=p,base=b,rows={}};if k=='invincible' then state.guard=damageState() end;C.active[k]=state
  local ok,err=pcall(function()
    for _,x in ipairs(rows) do
      same(x.a,x.before);state.rows[#state.rows+1]=x
      if x.before~=x.after then changed(x.a,x.after) end
    end
    if state.guard then damageBit(state.guard,false) end
  end)
  if not ok then
    local restored=true
    if state.guard then restored=pcall(damageBit,state.guard,true) end
    for i=#state.rows,1,-1 do local x=state.rows[i];local a=hex(x.a,#x.before//2);if a==x.after and a~=x.before then restored=pcall(changed,x.a,x.before) and restored elseif a~=x.before then restored=false end end
    if restored then C.active[k]=nil end
    error(err,0)
  end
end
function C.offAll()
  TLC.Tools803.stop()
  local keys={};for k in pairs(C.active) do keys[#keys+1]=k end
  local errors={};for _,k in ipairs(keys) do local ok,err=pcall(C.toggle,k,false);if not ok then errors[#errors+1]=tostring(err) end end
  if #errors&gt;0 then error(table.concat(errors,' / '),0) end
end
end
-- Voyage 0.11.0.655540 only. No injected native functions or process-wide scans.
do
local X={active={}}
TLC.Extra11=X
local defs={
 seedCountdown={0x5C24311,'F3 0F 5C CE F3 0F 11 8B 1C 03 00 00 E8 9E 90 E3 FF 0F 57 C0 0F 2F 83 1C 03 00 00 72 16 48 8B CB E8 8A 76 E3 FF 48 8B 03','0F 1F 40 00'},
 -- Shared firing path: ordinary ballistic magazines, including NPCs if they use it.
 ammo={0x5C000E5,'FF CA 48 8B CB FF 90 A0 09 00 00 B0 01 48 83 C4 20 5B C3','66 90'}}
local function bytes(t)
 local a={};for x in t:gmatch('%x%x')do a[#a+1]=tonumber(x,16)end;return a
end
local function matches(a,s)
 local v=readBytes(a,#s,true);if type(v)~='table' or #v~=#s then return false end
 for i=1,#s do if v[i]~=s[i]then return false end end;return true
end
local function hex(s)
 local a={};for i=1,#s do a[i]=('%02X'):format(s[i])end;return table.concat(a,' ')
end
local function identity()
 local pid=getOpenedProcessID(); local base=getAddressSafe('VoyageSteam-Win64-Shipping.exe')
 assert(pid and pid&gt;0 and base and TLC.U.base==base,'Подключитесь к игре с помощью верхнего пункта таблицы.')
 local p=readInteger(base+0x3c);assert(p and p&gt;=0x40 and p&lt;0x10000 and readInteger(base+p)==0x4550 and readInteger(base+p+8)==0x6EA3F16C and readInteger(base+p+0x50)==0xCDAB000,'Версия загруженной игры изменилась.')
 return pid,base
end
local function assemble(at,guard,replacement)
 local s=('assert(%X,%s)\n%X:\ndb %s'):format(at,hex(guard),at,hex(replacement))
 local ok,msg=autoAssemble(s);assert(ok,tostring(msg or 'Cheat Engine не смог применить изменение.'))
 assert(matches(at,replacement),'Не удалось проверить результат записи.')
end
local function fogTarget(base)
 local e=readQword(TLC.U.ge); assert(TLC.U.isA(e,'Engine'),'Движок ещё не готов.')
 local off,size=TLC.refOffset(e,'GameViewport');assert(off==0xd78 and size==8,'Изменилось поле GameViewport.')
 local o=readQword(e+off);assert(TLC.U.isA(o,'GameViewportClient'),'Игровой экран ещё не готов.')
 local ok,entry=TLC.valid(o);assert(ok and entry,'Игровой экран недоступен.')
 local vt=readQword(o+0x28);assert(vt and readQword(vt+0x38)==base+0x1898ac0 and matches(base+0x1898ac0,bytes('48 8D 81 90 00 00 00 C3')),'Изменился формат параметров отображения.')
 assert(matches(base+0x3094770,bytes('8B 41 10 C1 E8 08 24 01 48 83 C4 20 5B C3')) and
        matches(base+0x35b7895,bytes('48 8D 51 48 48 8D 4C 24 20 E8 5D A4 4A FF F7 44 24 30 00 01 00 00 74 2B')),'Не подтверждён параметр тумана.')
 local serial=readInteger(entry+16);assert(serial~=nil,'Не удалось проверить объект игрового экрана.')
 return o+0xc9,o,entry,serial
end
local function setBit(at,want)
 local old=readBytes(at,1);assert(type(old)=='number','Не удаётся прочесть параметр тумана.')
 local v=(old&amp;0xfe)|want
 if v~=old then assert(writeBytes(at,v),'Не удалось изменить видимость тумана.');local new=readBytes(at,1);assert(new and (new&amp;1)==want,'Не удалось проверить видимость тумана.') end
 return old&amp;1
end
function X.toggle(key,on)
 local old=X.active[key]
 assert(defs[key] or key=='clearWater','Неизвестный параметр.')
 if not on and not old then return true end
 local pid,base=identity()
 if old and (old.pid~=pid or old.base~=base)then X.active[key]=nil;old=nil end
 if old and on then X.toggle(key,false);old=nil end
 if not on and not old then return true end
 if key=='clearWater' then
  if on then
   local addr,obj,entry,serial=fogTarget(base)
   local bit=assert(readBytes(addr,1),'Не удалось прочитать флаг тумана.')&amp;1
   X.active[key]={pid=pid,base=base,obj=obj,entry=entry,serial=serial,bit=bit}
   local ok,err=pcall(setBit,addr,0)
   if not ok then pcall(X.toggle,key,false);error(err,0) end
  else
   local valid,entry=TLC.valid(old.obj)
   if valid and entry==old.entry and readInteger(entry+16)==old.serial then
    local addr,obj=fogTarget(base)
    if obj==old.obj then setBit(addr,old.bit)end
   end
   X.active[key]=nil
  end
  return true
 end
 local d=defs[key];local original=bytes(d[2]);local patch=bytes(d[3]);local patched={table.unpack(original)}
 for i,b in ipairs(patch)do patched[i]=b end
 local addr=base+d[1]
 if on then
  assert(matches(addr,original),'Ожидаемый код игры не совпал. Отключите другие таблицы.')
  X.active[key]={pid=pid,base=base}
  local ok,err=pcall(assemble,addr,original,patch)
  if not ok then pcall(X.toggle,key,false);error(err,0) end
 else
  if not matches(addr,original) then
   assert(matches(addr,patched),'Код был изменён другим модом. Восстановление отменено.')
   local undo={};for i=1,#patch do undo[i]=original[i] end;assemble(addr,patched,undo)
  end
  X.active[key]=nil
 end
 return true
end
function X.forget() X.active={} end
end

-- The Last Caretaker 0.11.0.655540. All edits below are reflected gameplay data.
do
local W={active={},selected=0};TLC.W11=W
local function finite(x) return type(x)=='number' and x==x and math.abs(x)&lt;1e11 end
local function range(x,lo,hi) assert(finite(x) and x&gt;=lo and x&lt;=hi,'Значение вне допустимого диапазона');return x end
local q=readQword
local function fld(o,name,off,n,ty)
 local a,b,f,t=TLC.refOffset(o,name)
 assert(a==off and b==n and t==ty,'Не удалось подтвердить игровое поле '..name)
 return o+a,f
end
local function ident(o)
 local ok,e=TLC.valid(o);assert(ok,'Игровой объект недоступен')
 local serial=readInteger(e+16);assert(serial,'Не удалось прочитать идентификатор объекта')
 return {o,e,serial}
end
local function alive(id)
 if not id then return false end
 local ok,e=TLC.valid(id[1]);return ok and e==id[2] and readInteger(e+16)==id[3]
end
local function pointer(o,n,off,kind)
 local v=q(fld(o,n,off,8,'ObjectProperty'));assert(TLC.U.isA(v,kind),'Объект '..n..' недоступен');return v
end
local function level(w) return pointer(w,'PersistentLevel',0x30,'Level') end
local function clock(w)
 local l=level(w); local a=q(l+0xa0);local n=readInteger(l+0xa8);local cap=readInteger(l+0xac)
 assert(a and a&gt;0x10000 and n and cap and n&gt;=1 and cap&gt;=n and cap&lt;=100000,'Список акторов уровня недоступен')
 for i=0,n-1 do
  local o=q(a+8*i)
  if o and o&gt;0x10000 and TLC.U.c(o)=='BP_PersistentWorldTime_C' and TLC.valid(o) and q(o+32)==l then
   pointer(o,'UDS',0x2e8,'Ultra_Dynamic_Sky_C')
   return o
  end
 end
 error('Часы мира не найдены. Загрузите игровое сохранение.',0)
end
local function subs(w)
 -- TMap&lt;UClass*,USubsystem*&gt; on UWorld. Verify exact class key AND owning world.
 local a=q(w+0x9f0);local n=readInteger(w+0x9f8);local cap=readInteger(w+0x9fc)
 assert(a and a&gt;0x10000 and n and cap and n&gt;=1 and cap&gt;=n and cap&lt;=1024,'Коллекция подсистем недоступна')
 for i=0,n-1 do
  local row=a+i*24;local cl=q(row);local v=q(row+8)
  if v and v&gt;0x10000 and cl and cl&gt;0x10000 and q(v+16)==cl and q(v+32)==w and TLC.U.isA(v,'VoyageWeatherSubsystem') then return v end
 end
 error('Погодная подсистема текущего мира недоступна',0)
end
local ops={f={readFloat,writeFloat},d={readDouble,writeDouble},b={function(a)return readBytes(a,1)end,writeBytes}}
local function set(st,id,addr,ty,val)
 local op=ops[ty];assert(finite(val));local now=op[1](addr);assert(finite(now),'Недоступное значение игрового поля')
 local v=st.mem[addr];if v and (v.id[2]~=id[2] or v.id[3]~=id[3]) then v=nil;st.mem[addr]=nil end
 local target=ty=='f' and string.unpack('&lt;f',string.pack('&lt;f',val)) or val
 if now==target then return false end
 if not v then v={id=id,old=now,ty=ty};st.mem[addr]=v end
 -- Record the intended value before writing so a read-back failure cannot lose ownership.
 v.pending=target
 assert(op[2](addr,target),'Не удалось изменить игровое поле')
 local observed=op[1](addr);assert(finite(observed) and observed==target,'Игра не подтвердила значение времени или погоды')
 v.last=target;v.pending=nil;return true
end
local function modified(o)
 local a,desc=fld(o,'Modified',0x2c8,1,'BoolProperty')
 assert(readBytes(desc+0x72,1)==1 and readBytes(desc+0x73,1)==255,'Изменилось описание флага погоды')
 assert(writeBytes(a,1),'Не удалось обновить погоду')
end
-- Distinguish a recycled slot from a failed read. Only a proven stale owner may be forgotten.
local function restoreOwner(id)
 local o,e,serial=id[1],id[2],id[3]
 local owner=q(e+8);local cur=readInteger(e+16)
 assert(owner~=nil and cur~=nil,'Не удалось проверить владельца поля; повторите отключение')
 if owner~=o or cur~=serial then return false end
 local flags=readInteger(e+4);local oflags=readInteger(o+8)
 assert(flags~=nil and oflags~=nil,'Не удалось проверить состояние объекта; повторите отключение')
 if (flags&amp;0x10200000)~=0 or (oflags&amp;0x18010)~=0 then return false end
 local ok,entry=TLC.valid(o);assert(ok and entry==e,'Не удалось подтвердить объект; повторите отключение')
 return true
end
function W.stop(key)
 local st=W.active[key];if not st then return end
 st.stopping=true
 assert(getOpenedProcessID()==st.pid,'Выберите прежний процесс игры и повторите отключение')
 local function restore(a,v)
  if restoreOwner(v.id) then
   local op=ops[v.ty];local now=op[1](a)
   assert(type(now)=='number','Не удалось прочитать поле при отключении')
   -- A value already restored, or changed independently by the game, is no longer ours.
   if now~=v.old and (now==v.last or now==v.pending) then
    assert(op[2](a,v.old),'Не удалось вернуть игровое поле; повторите отключение')
    assert(op[1](a)==v.old,'Исходное значение поля не подтверждено; повторите отключение')
   end
  end
  st.mem[a]=nil
 end
 -- Numeric inputs may be restored only after the actual clock override flag is released.
 if st.flag and st.mem[st.flag] then restore(st.flag,st.mem[st.flag]) end
 local err
 for a,v in pairs(st.mem) do
  local ok,why=pcall(restore,a,v);if not ok and not err then err=why end
 end
 if err then error(err,0) end
 for o,id in pairs(st.dirty) do
  local ok,why=pcall(function() if restoreOwner(id) then modified(o) end end)
  if ok then st.dirty[o]=nil elseif not err then err=why end
 end
 if err then error(err,0) end
 W.active[key]=nil
end
local climate={'MaxTemp','MinTemp','Temperature','Precipitation','Thunder','CloudCoverage','FogDensity'}
local wind={'Direction','SpeedInKm'}
local function fields(st,o,n,off,names)
 local c=names==climate;local a,f=fld(o,n,off,c and 40 or 16,'StructProperty')
 local def=q(f+0x70);local k=c and 'VoyageWorldClimate' or 'VoyageWorldWind'
 assert(TLC.valid(def) and TLC.U.n(def)==k,'Неверный тип структуры '..n)
 if not st.structs[def] then
  local p=q(def+0x50);local got={};for i=1,64 do if not p or p&lt;0x10000 then break end
   local tt=q(p+8)
   if tt and TLC.U.name(readInteger(tt+8))=='FloatProperty' and readInteger(p+0x34)==4 then got[TLC.U.name(readInteger(p+0x20))]=readInteger(p+0x44) end
   p=q(p+0x18)
  end
  for i,s in ipairs(names) do assert(got[s]==4+4*i,'Изменилось поле погоды '..s) end
  st.structs[def]=true
 end
 return a
end
local function getvals(a,names)
 local t={};for i=1,#names do t[i]=range(readFloat(a+4+4*i),-100000,100000) end;return t
end
local function put(st,id,a,vals)
 local dirty=false
 for i,v in ipairs(vals) do dirty=set(st,id,a+4+4*i,'f',v) or dirty end
 return dirty
end
local function volumes(sys)
 local a=fld(sys,'WeatherVolumes',0x60,80,'MapProperty')
 local ptr=q(a);local count=readInteger(a+8);local cap=readInteger(a+12);local bits=readInteger(a+0x28);local capbits=readInteger(a+0x2c)
 assert(ptr and ptr&gt;0x10000 and count and cap and bits and capbits and count&gt;=1 and count&lt;=cap and cap&lt;=4096 and bits==count and capbits&gt;=bits,'Не удалось проверить области погоды')
 local words=capbits&gt;128 and q(a+0x20) or a+0x10
 assert(words and words&gt;0x10000)
 local arr={};local mask
 for i=0,count-1 do
  if i%32==0 then mask=assert(readInteger(words+(i//32)*4)) end
  if (mask &amp; (1&lt;&lt;(i%32)))~=0 then
   local v=q(ptr+i*24+8);if TLC.U.isA(v,'VoyageWeatherVolume') then arr[#arr+1]=v end
  end
 end
 assert(#arr&gt;0,'В этой области нет загруженных погодных объёмов');return arr
end
-- Current-build climate presets. Only scalar climate is affected; wave assets and wind have separate ownership.
W.presets={
 {name="Calm",values={24,15,20,0,1,0.25,0}},
 {name="Cheat_Default",values={100,-100,-100,0,1,0.46475985646247864,0.009999999776482582}},
 {name="Cloudy_Rain",values={20,10,15,20,0,0.6499999761581421,0}},
 {name="Default",values={30,15,30,0,1,0.30000001192092896,0.009999999776482582}},
 {name="Fog",values={15,10,10,0,0,0.8500000238418579,0.4000000059604645}},
 {name="HeavySnow",values={-60,-60,-60,50,0,0.800000011920929,0.05000000074505806}},
 {name="High_Waves",values={15,10,12,100,10,1,0}},
 {name="LightSnow",values={-45,-45,-45,5,0,0.30000001192092896,0.019999999552965164}},
 {name="LightSnow_LowTemp",values={-5,-5,-5,5,0,0.30000001192092896,0.019999999552965164}},
 {name="LightSnow_Test",values={-50,-50,-50,50,0,0.17499999701976776,0.009999999776482582}},
 {name="MediumSnow",values={-50,-50,-50,8,0,0.5,0.02500000037252903}},
 {name="Mid_Waves",values={24,15,20,0,0.25,0.699999988079071,0}},
 {name="Mid_Waves_cloudy",values={24,15,20,0,0.25,0.44999998807907104,0}},
 {name="Rain",values={20,10,15,35,0.20000000298023224,0.3499999940395355,0}},
 {name="Snow_Biome_Default",values={-40,-40,-40,1.25,0,0.125,0.009999999776482582}},
 {name="Storm",values={25,15,20,100,0.5,1.5,0.009999999776482582}},
 {name="Storm_NoLightning",values={24,15,20,100,0,1,0}},
 {name="Strong_Storm",values={25,15,20,100,1,1.5,0.009999999776482582}},
 {name="Sunny",values={30,25,30,0,0,0.10000000149011612,0}},
 {name="cloudy",values={20,15,15,0,0,0.3499999940395355,0.029999999329447746}},
}
local function setup(st,key)
 local w=st.w[1]
 if key=='time' or key=='noon' then
  local o=clock(w);st.o=ident(o);st.t=fld(o,'WorldTime',0x2c0,8,'DoubleProperty');st.start=fld(o,'StartOverrideTime',0x2e0,8,'DoubleProperty')
  st.value=fld(o,'OverrideTime',0x2d0,8,'DoubleProperty');local f;st.flag,f=fld(o,'bOverrideTime',0x2d8,1,'BoolProperty')
  assert(readBytes(f+0x72,1)==1 and readBytes(f+0x73,1)==255 and readBytes(st.flag,1)==0,'Уже используется другой режим часов')
 elseif key=='gametime' then
  local o=pointer(level(w),'WorldSettings',0x2b8,'WorldSettings');st.o=ident(o);st.t=fld(o,'TimeDilation',0x3e0,4,'FloatProperty')
  st.lo=range(readFloat(fld(o,'MinGlobalTimeDilation',0x3ec,4,'FloatProperty')),0,1);st.hi=range(readFloat(fld(o,'MaxGlobalTimeDilation',0x3f0,4,'FloatProperty')),1,1000)
 else
  local o=subs(w);st.o=ident(o);local wet=key=='weather';st.names=wet and climate or wind
  st.t=fields(st,o,wet and 'CurrentClimate' or 'CurrentWind',wet and 0xc8 or 0xf0,st.names)
  st.captured=getvals(st.t,st.names);volumes(o)
 end
end
local function apply(st,key,v1,v2,force)
 if key=='time' or key=='noon' then
  local v=(key=='noon' and 12 or range(v1,0,24))%24*100
  set(st,st.o,st.value,'d',v);set(st,st.o,st.start,'d',range(readDouble(st.t),0,1e10));set(st,st.o,st.flag,'b',1)
 elseif key=='gametime' then set(st,st.o,st.t,'f',range(v1,math.max(st.lo,0.01),math.min(20,st.hi)))
 else
  local now=getTickCount();if not force and st.next and now&lt;st.next then return end;st.next=now+350
  local wet=key=='weather';local values
  if wet then
   local idx=W.selected or 0;assert(idx==0 or W.presets[idx],'Некорректный номер погодного пресета')
   values=idx~=0 and W.presets[idx].values or st.captured
  else values={range(v2,0,360)%360,range(v1,0,300)} end
  local sys=st.o[1];local list=volumes(sys);local seen={}
  for _,o in ipairs(list)do
   local id=ident(o);local n=wet and 'Climate' or 'Wind';local p=q(fld(o,'WeatherPreset',0x268,8,'ObjectProperty'))
   local changed=false
   if TLC.U.isA(p,'VoyageWeatherPreset') then
    if seen[p]==nil then seen[p]=put(st,ident(p),fields(st,p,n,wet and 0xa0 or 0xc8,st.names),values) end
    changed=seen[p]
   end
   changed=put(st,id,fields(st,o,n,wet and 0x278 or 0x2a0,st.names),values) or changed
   if changed then st.dirty[o]=id;modified(o) end
  end
  put(st,st.o,st.t,values)
 end
end
function W.start(key,v1,v2)
 assert(key=='time' or key=='noon' or key=='gametime' or key=='weather' or key=='wind')
 if W.active[key] then if W.active[key].stopping then W.stop(key) else return end end
 if (key=='time' and W.active.noon) or (key=='noon' and W.active.time) then error('Сначала выключите второй режим часов.',0) end
 local st={pid=getOpenedProcessID(),w=ident(TLC.world()),mem={},structs={},dirty={}}
 setup(st,key);W.active[key]=st
 local ok,err=pcall(apply,st,key,v1,v2,true);if not ok then pcall(W.stop,key);error(err,0) end
end
function W.tick(key,v1,v2)
 local st=W.active[key];if not st then return end
 if st.stopping then error('Отключение ещё не завершено. Повторите отключение.',0) end
 local ok,err=pcall(function()
  assert(getOpenedProcessID()==st.pid and alive(st.w) and TLC.world()==st.w[1] and alive(st.o),'Сменился игровой мир. Включите пункт заново.')
  apply(st,key,v1,v2,false)
 end)
 if not ok then pcall(W.stop,key);error(err,0) end
end
end

-- Only changes ItemCount in an existing stack, after revalidating the selected slot.
do
local I={};TLC.inventory11=I
local U=TLC.U
local function snap(o) local ok,e=TLC.valid(o);if ok then return {o,readInteger(o+12),readInteger(e+16)} end end
local function same(a,b) return a and b and a[1]==b[1] and a[2]==b[2] and a[3]==b[3] end
local function fieldStruct(c,n)
 if not TLC.valid(c) then return end
 local f=readQword(c+0x50)
 for i=1,128 do
  if not f or f&lt;65536 then return end
  if U.name(readInteger(f+32))==n then return readInteger(f+0x44),readInteger(f+0x34),f,U.name(readInteger(readQword(f+8)+8)) end
  f=readQword(f+24)
 end
end
local function schema(inv)
 local off,sz,mp,kind=TLC.refOffset(inv,'Items')
 assert(kind=='MapProperty' and off==0x470 and sz==80,'Структура инвентаря не совпадает.')
 local vo=readInteger(mp+0x80);local stride=readInteger(mp+0x8c)
 local vp=readQword(mp+0x78);local kp=readQword(mp+0x70);local st=readQword(vp+0x70)
 assert(vo==8 and stride==160 and U.name(readInteger(readQword(kp+8)+8))=='IntProperty' and U.n(st)=='VoyageItemSerialize','Формат слотов изменился.')
 local no,ns,_,nt=fieldStruct(st,'AssetName');local da,ds,df,dt=fieldStruct(st,'Data')
 assert(no==8 and ns==8 and nt=='NameProperty' and da==24 and ds==120 and dt=='StructProperty','Формат записи предмета изменился.')
 local inner=readQword(df+0x70);local co,cs,_,ct=fieldStruct(inner,'ItemCount')
 assert(U.n(inner)=='VoyageItemData' and co==0 and cs==4 and ct=='IntProperty','Поле количества не подтверждено.')
 local stamp,stampSize,_,stampTy=fieldStruct(inner,'Timestamp')
 assert(stamp==0x68 and stampSize==8 and stampTy=='Int64Property','Изменилось поле времени создания предмета.')
 local wo,ws,_,wt=fieldStruct(st,'Item');assert(wo==16 and ws==8 and wt=='WeakObjectProperty','Формат ссылки на предмет изменился.')
 return off,vo+no,vo+da+co,stride,vo+wo
end
local bags={{'WeightInventory','Рюкзак'},{'VaultInventory','Хранилище'},{'OutputInventory','Выходной отсек'}}
function I.rows()
 local p=TLC.player(true);local wid=snap(TLC.world());local pid=snap(p);local out={}
 for _,g in ipairs(bags) do
  local of,os,_,ot=TLC.refOffset(p,g[1]);local bag=of and os==8 and ot=='ObjectProperty' and readQword(p+of)
  if bag and U.isA(bag,'VoyageBaseInventoryComponent') then
   local bo=snap(bag);local o,no,co,stride,wo=schema(bag)
   local m=bag+o;local data=readQword(m);local count=readInteger(m+8);local cap=readInteger(m+12);local nbits=readInteger(m+40)
   assert(count and cap and nbits and count&gt;=0 and count&lt;=cap and count&lt;=8192 and cap&lt;=65536 and nbits==count,'Слоты обновляются. Открой список ещё раз.')
   if count&gt;0 then
    local bw=readQword(m+32);if bw==0 then bw=m+16 end
    assert(bw and data and data&gt;=65536,'Память инвентаря недоступна.')
    for j=0,count-1 do
     local bits=readInteger(bw+4*(j//32));assert(bits,'Список слотов недоступен.')
     if bits &amp; (1&lt;&lt;(j%32))~=0 then
      local a=data+j*stride;local nm=readInteger(a+no);local nu=readInteger(a+no+4);local name=nm and U.name(nm)
      local slot=readInteger(a);local countNow=readInteger(a+co)
      if name and name~='?' and name~='None' and slot and countNow and countNow&gt;0 and countNow&lt;=1000000 then
       local lim=9999;local editable=false;local idx=readInteger(a+wo);local serial=readInteger(a+wo+4)
       if idx and serial and serial&gt;0 then
        local asset,entry=U.at(idx)
        if entry and readInteger(entry+16)==serial and TLC.valid(asset) and U.n(asset)==name then
         local so,ss,_,st=TLC.refOffset(asset,'MaxStackCount')
         if so and ss==4 and st=='IntProperty' then local max=readInteger(asset+so);if max and max&lt;=1000000 then editable=true;if max&gt;0 then lim=math.min(lim,max) end end end
        end
       end
       local label=(TLC.labels11 and TLC.labels11[name]) or name
       out[#out+1]={w=wid,p=pid,bag=bo,bagKey=g[1],slot=slot,nm=nm,nu=nu,name=name,qty=countNow,a=a+co,limit=lim,editable=editable,stamp=readQword(a+co+0x68),idx=idx,serial=serial,
        text=('%s · %s  ×%d  [слот %d]'):format(g[2],label,countNow,slot)}
      end
     end
    end
   end
  end
 end
 return out
end
function I.change(row,n)
 assert(type(n)=='number' and n%1==0 and n&gt;=1 and n&lt;=9999,'Допустимое количество от 1 до 9999.')
 for _,c in ipairs(I.rows()) do
  if same(c.w,row.w) and same(c.p,row.p) and same(c.bag,row.bag) and c.bagKey==row.bagKey and c.slot==row.slot and c.nm==row.nm and c.nu==row.nu then
   assert(c.stamp and c.stamp==row.stamp and c.idx==row.idx and c.serial==row.serial and c.a==row.a and
    readQword(c.a+0x68)==row.stamp and readInteger(c.a-32)==row.slot and readInteger(c.a-16)==row.nm and readInteger(c.a-12)==row.nu and
    readInteger(c.a-8)==row.idx and readInteger(c.a-4)==row.serial,'Ячейка или предмет уже изменились. Открой список заново.')
   assert(c.qty==row.qty and readInteger(c.a)==row.qty,'Количество успело измениться. Открой список заново.')
   if n~=c.qty then assert(c.editable,'Игра не подтвердила описание предмета. Запись отменена.');assert(n&lt;=c.limit,'Максимум в одной ячейке: '..c.limit);assert(writeInteger(c.a,n) and readInteger(c.a)==n,'Не удалось записать количество.') end
   return true
  end
 end
 error('Предмет переместился или сменился персонаж. Открой список заново.',0)
end
end
TLC.labels11={
["DA_Aluminium_Scraps"]="Алюминиевый лом",
["DA_AmmoBox_FlexImpact"]="Пистолетный Flex",
["DA_AmmoBox_HeavyDutySlammers"]="Винтовочный Slam",
["DA_AmmoBox_LuxCorePenetrators"]="Снайперский Lux",
["DA_AmmoBox_ShardStorm"]="Пистолетный Shard",
["DA_AmmoBox_TheRod"]="Снайперский Rod",
["DA_AmmoBox_Tracer"]="Винтовочный Trace",
["DA_AmmoBox_TriComposite"]="Винтовочный Tri",
["DA_Ammo_Bolt_Rifle_762"]="Винтовочный Slam",
["DA_Ammo_Bolt_Sniper_127_Lux"]="Снайперский Lux",
["DA_Ammo_Bolt_Sniper_Rod"]="Снайперский Rod",
["DA_Ammo_FlexImpact"]="Пистолетный Flex",
["DA_Ammo_ShardStorm"]="Пистолетный Shard",
["DA_Ammo_Tracer"]="Винтовочный Trace",
["DA_Ammo_TriComposite"]="Винтовочный Tri",
["DA_BioM"]="BioM",
["DA_Building_Eden_Frame_Small"]="Рама Эдема, малая",
["DA_Building_Eden_Tile_Extender_4x2"]="Плита Эдема, расширение 4x2",
["DA_Building_Eden_Tile_Floor_8x8_Beam"]="Плита Эдема",
["DA_Building_Eden_Tile_Floor_8x8_Beam_Farm"]="Плита Эдема, грядка",
["DA_Building_Eden_Tile_Floor_8x8_Beam_Pillar"]="Плита Эдема, колонна",
["DA_Building_Eden_Tile_Floor_8x8_Beam_Pillar_Farm"]="Плита Эдема, колонна с грядкой",
["DA_Building_Eden_Tile_Floor_8x8_Corner"]="Плита Эдема, угловая",
["DA_Building_Eden_Tile_Floor_8x8_Corner_Farm"]="Плита Эдема, угловая грядка",
["DA_Building_Eden_Tile_Stair_Extension"]="Плита Эдема, лестница",
["DA_Cable_Data"]="Кабель данных",
["DA_Cable_Electricity"]="Электрический кабель",
["DA_Cable_Electricity_Mounted"]="Закреплённый электрокабель",
["DA_Cable_Extender_Data"]="Удлинитель кабеля данных",
["DA_Cable_Extender_Electricity"]="Удлинитель электрокабеля",
["DA_Cable_Extender_Fuel"]="Удлинитель топливного шланга",
["DA_Cable_Extender_Gas"]="Удлинитель газового шланга",
["DA_Cable_Extender_Wall_MultipleSocket_LevelOnly"]="Настенный паровой переходник",
["DA_Cable_Extender_Water"]="Удлинитель водяного шланга",
["DA_Cable_Fuel"]="Топливный шланг",
["DA_Cable_Gas"]="Газовый шланг",
["DA_Cable_Hook"]="Трос с крюком",
["DA_Cable_Mooring"]="Швартовый трос",
["DA_Cable_Water"]="Водяной шланг",
["DA_CameraDrone"]="Фотодрон",
["DA_Cartridge_100MDash"]="PECO Атлетика — бег на 100 м",
["DA_Cartridge_Amiga_Boing_Ball"]="Мяч Amiga Boing",
["DA_Cartridge_Javelin"]="PECO Атлетика — метание копья",
["DA_Cartridge_Last_Bastions"]="PECO — Прилив",
["DA_Cartridge_Mod_Manifest_Chant"]="Песнь манифеста",
["DA_Cartridge_Mosetris"]="Приливы",
["DA_Cartridge_Multima_XI"]="Multima XI",
["DA_Cartridge_TripleJump"]="PECO Атлетика — тройной прыжок",
["DA_Cash_Fabric_Scraps"]="Доллар выживания США",
["DA_Cash_Plastic_Scraps"]="Банкнота Континентального резерва",
["DA_Chromite_Nugget"]="Самородок хромита",
["DA_Cobalt_Nugget"]="Самородок кобальта",
["DA_Consumable_Battery"]="Расходный аккумулятор",
["DA_Consumable_BatteryLarge"]="Большой расходный аккумулятор",
["DA_Consumable_BatteryMedium"]="Средний расходный аккумулятор",
["DA_Consumable_ChargeInjector"]="Инжектор заряда",
["DA_Copper_Nugget"]="Самородок меди",
["DA_Copper_Scraps"]="Медный лом",
["DA_DronePhoto"]="Обучающая кассета",
["DA_Equipment_ArmorChestHeavy"]="Тяжёлая нагрудная броня",
["DA_Equipment_ArmorChestLight"]="Лёгкая нагрудная броня",
["DA_Equipment_ArmorChestMedium"]="Средняя нагрудная броня",
["DA_Equipment_ArmorHeadHeavy"]="Тяжёлый шлем",
["DA_Equipment_ArmorHeadLight"]="Лёгкий шлем",
["DA_Equipment_ArmorHeadMedium"]="Средний шлем",
["DA_Equipment_ArmorLegsHeavy"]="Тяжёлая броня ног",
["DA_Equipment_ArmorLegsLight"]="Лёгкая броня ног",
["DA_Equipment_ArmorLegsMedium"]="Средняя броня ног",
["DA_Equipment_Armor_Chest_Heavy"]="Нагрудная броня ABC",
["DA_Equipment_Armor_Chest_Light"]="Нагрудная броня",
["DA_Equipment_Armor_Chest_Medium"]="Нагрудная броня",
["DA_Equipment_Armor_Chest_Reinforced"]="Нагрудная броня",
["DA_Equipment_Armor_Head"]="Шлем",
["DA_Equipment_Armor_Head_Heavy"]="Тяжёлый шлем",
["DA_Equipment_Armor_Head_Light"]="Лёгкий шлем",
["DA_Equipment_Armor_Head_Medium"]="Средний шлем",
["DA_Equipment_Armor_Head_Reinforced"]="Усиленный шлем",
["DA_Equipment_Armor_Legs_BugStompers"]="Давилки жуков (броня ног)",
["DA_Equipment_Armor_Legs_Heavy"]="Броня ног",
["DA_Equipment_Armor_Legs_Light"]="Броня ног",
["DA_Equipment_Armor_Legs_Medium"]="Броня ног",
["DA_Equipment_Armor_Legs_Reinforced"]="Броня ног",
["DA_Equipment_Armor_Shoulder"]="Наплечники",
["DA_Equipment_Back_Battery_Large"]="ONi MegaCell",
["DA_Equipment_Back_Battery_Medium"]="ONi VoltPlus",
["DA_Equipment_Back_Battery_Small"]="ONi SparkCell",
["DA_Equipment_Back_Petrol_Large"]="ONi PetroMax",
["DA_Equipment_Back_Petrol_Medium"]="ONi PetroFlow",
["DA_Equipment_Back_Petrol_Small"]="ONi FuelLite",
["DA_Equipment_Binoculars"]="Полевой бинокль",
["DA_Equipment_Body_Light"]="Нательный фонарь",
["DA_Equipment_BotController"]="Контроллер бота",
["DA_Equipment_DismantleTool"]="Инструмент разборки",
["DA_Equipment_Eclipse_HeadLight"]="Затмение",
["DA_Equipment_FarmingTool"]="Фермерский инструмент",
["DA_Equipment_Flashlight"]="Ручной прожектор",
["DA_Equipment_HeadLight"]="Факел",
["DA_Equipment_LightLancer_HeadLight"]="Копейщик",
["DA_Equipment_Nebula_HeadLight"]="Туманность",
["DA_Equipment_NightVision"]="Ночной прицел",
["DA_Equipment_Recovery_Generator"]="Восстанавливающий генератор",
["DA_Equipment_RepairTool"]="Ремонтный инструмент",
["DA_Equipment_ScanTool"]="Сканер реплик",
["DA_Equipment_Telescope"]="Латунный телескоп",
["DA_Equipment_UVLightVision"]="Тёмное зрение",
["DA_Equipment_UV_HeadLight"]="УФ-лампа",
["DA_Equipment_WaterJet"]="Ручной водомёт TideRipper(tm)",
["DA_Equipment_WaterJet_V2"]="Двойной водомёт TideRipper(tm)",
["DA_Fabric_Scraps"]="Обрезки ткани",
["DA_Food_Bone-Fortify"]="Укрепление костей",
["DA_Food_Digestive_Overdrive"]="Пищеварительный форсаж",
["DA_Food_Endura-Growth"]="Выносливый рост",
["DA_Food_Genesis_Prime"]="Высший генезис",
["DA_Food_High-FatEnergy"]="Высокожировое",
["DA_Food_Hyper-Evolution"]="Гиперэволюция",
["DA_Food_ImmuneBoost"]="Усиление иммунитета",
["DA_Food_MegaFat"]="[DEV] Мегажир",
["DA_Food_Mind_Surge"]="Всплеск разума",
["DA_Food_MitochondrialSurge"]="Митохондриальный всплеск",
["DA_Food_MuscleFortification"]="Укрепление мышц",
["DA_Food_NaniteInfusion"]="Нанитовое вливание",
["DA_Food_Neuro-Boost"]="Нейроускорение",
["DA_Food_Nutri-Core"]="Нутри-ядро",
["DA_Food_PhysiqueFuel"]="Топливо для тела",
["DA_Glass_Scraps"]="Битое стекло",
["DA_Gold_Nugget"]="Золотой самородок",
["DA_Graphite_Nugget"]="Самородок графита",
["DA_Grenade_Ignition_Electric"]="Запал гранаты",
["DA_Grenade_Ignition_O2"]="Запал гранаты",
["DA_Grenade_Ignition_Petrol"]="Запал гранаты",
["DA_Hematite_Nugget"]="Самородок гематита",
["DA_HiTech_Scraps"]="Высокотехнологичный лом",
["DA_Hook_Attachment"]="Насадка-крюк",
["DA_HumanSeed"]="Человеческое семя",
["DA_Iron_Nugget"]="Железный самородок",
["DA_ItemLoot_Car"]="Ржавый автомобиль",
["DA_ItemLoot_Car_Door"]="Дверь автомобиля",
["DA_ItemLoot_CrateLarge"]="Большой ящик",
["DA_ItemLoot_CrateLarge_Heavy"]="Большой ящик",
["DA_ItemLoot_CrateSmall"]="Ящик",
["DA_ItemLoot_DisplayBrokenA"]="Сломанный дисплей",
["DA_ItemLoot_DisplayBrokenB"]="Сломанный дисплей",
["DA_ItemLoot_DisplayBroken_New"]="Сломанный дисплей",
["DA_ItemLoot_DisplayBroken_Small"]="Сломанный дисплей",
["DA_ItemLoot_GasBoilerPart"]="Деталь газового котла",
["DA_ItemLoot_HousePlant_01"]="Искусственное растение",
["DA_ItemLoot_LaserBob"]="Сломанный Лазерный Боб",
["DA_ItemLoot_Lazarus_Tech_1"]="Старая колба Лазаря",
["DA_ItemLoot_Lazarus_Tech_2"]="Старый цилиндр Лазаря",
["DA_ItemLoot_Lazarus_Tech_3"]="Старый контейнер семян Лазаря",
["DA_ItemLoot_Lazarus_Tech_4"]="Пустой контейнер человеческого семени",
["DA_ItemLoot_MechanicalLightBrokenA"]="Сломанный робот",
["DA_ItemLoot_MechanicalLightBrokenB"]="Сломанный робот",
["DA_ItemLoot_Metal_00"]="Сломанный электромотор",
["DA_ItemLoot_Metal_02"]="Металлическая урна",
["DA_ItemLoot_Metal_03"]="Старый нагревательный элемент",
["DA_ItemLoot_Metal_04"]="Сломанный электроконтроллер",
["DA_ItemLoot_Metal_05"]="Сломанная вентиляция",
["DA_ItemLoot_Metal_06"]="Металлическая пластина",
["DA_ItemLoot_Metal_07"]="Крышка вентиляции",
["DA_ItemLoot_Metal_Stair_012"]="Металлическая лестница",
["DA_ItemLoot_Metal_Stair_02"]="Настенная ступень",
["DA_ItemLoot_Painting_A"]="Картина",
["DA_ItemLoot_Robot_01"]="Сломанный робот",
["DA_ItemLoot_Robot_02"]="Сломанный робот",
["DA_ItemLoot_Robot_03"]="Сломанный робот",
["DA_ItemLoot_Robot_04"]="Сломанный робот",
["DA_ItemLoot_Robot_05"]="Сломанный робот",
["DA_ItemLoot_Robot_06"]="Сломанный торс робота",
["DA_ItemLoot_Robot_07"]="Сломанный робот",
["DA_ItemLoot_Robot_08"]="Сломанный робот",
["DA_ItemLoot_Robot_09"]="Сломанный робот",
["DA_ItemLoot_Robot_10"]="Сломанный робот",
["DA_ItemLoot_Robot_11"]="Сломанный робот",
["DA_ItemLoot_Robot_12"]="Сломанный робот",
["DA_ItemLoot_Robot_13"]="Сломанный робот",
["DA_ItemLoot_Robot_14"]="Сломанный робот",
["DA_ItemLoot_Robot_15"]="Сломанный робот",
["DA_ItemLoot_Robot_16"]="Сломанный робот",
["DA_ItemLoot_Robot_17"]="Сломанный робот",
["DA_ItemLoot_Robot_18"]="Сломанный робот",
["DA_ItemLoot_Robot_19"]="Сломанный робот",
["DA_ItemLoot_Robot_20"]="Сломанный робот",
["DA_ItemLoot_Robot_21"]="Сломанный робот",
["DA_ItemLoot_Robot_22"]="Сломанный робот",
["DA_ItemLoot_Robot_23"]="Сломанный робот",
["DA_ItemLoot_Robot_24"]="Сломанный робот",
["DA_ItemLoot_Robot_25"]="Сломанный робот",
["DA_ItemLoot_Robot_26"]="Сломанный робот",
["DA_ItemLoot_Robot_27"]="Сломанный робот",
["DA_ItemLoot_Robot_28"]="Сломанный робот",
["DA_ItemLoot_Robot_29"]="Сломанный робот",
["DA_ItemLoot_Robot_30"]="Сломанный робот",
["DA_ItemLoot_Robot_31"]="Сломанный робот",
["DA_ItemLoot_Robot_32"]="Сломанный робот",
["DA_ItemLoot_Robot_33"]="Сломанный робот",
["DA_ItemLoot_Robot_34"]="Сломанный робот",
["DA_ItemLoot_Robot_35"]="Сломанный робот",
["DA_ItemLoot_Robot_36"]="Сломанный робот",
["DA_ItemLoot_Robot_37"]="Сломанный робот",
["DA_ItemLoot_Robot_38"]="Сломанный робот",
["DA_ItemLoot_Robot_39"]="Сломанный робот",
["DA_ItemLoot_Robot_40"]="Сломанный робот",
["DA_ItemLoot_Robot_41"]="Сломанный робот",
["DA_ItemLoot_Robot_42"]="Сломанный робот",
["DA_ItemLoot_Robot_43"]="Сломанный робот",
["DA_ItemLoot_Robot_44"]="Сломанный робот",
["DA_ItemLoot_Robot_45"]="Сломанный робот",
["DA_ItemLoot_Robot_46"]="Сломанный робот",
["DA_ItemLoot_Robot_Angel_00"]="Сломанный Ангел",
["DA_ItemLoot_Robot_Angel_01"]="Сломанный Ангел",
["DA_ItemLoot_Robot_Full"]="Сломанный робот",
["DA_ItemLoot_Robot_Mosquito_00"]="Сломанный Комар",
["DA_ItemLoot_Robot_Mosquito_01"]="Сломанный Комар",
["DA_ItemLoot_Robot_New"]="Сломанный торс робота",
["DA_ItemLoot_RollerbabyShell"]="Корпус F.E.L.I.S.",
["DA_ItemLoot_RollerbabyShell_Scanitem"]="Корпус F.E.L.I.S.",
["DA_ItemLoot_Rollerboi"]="Сломанный Роллер",
["DA_ItemLoot_RottenShark"]="Сломанная Гнилая акула",
["DA_ItemLoot_SaveStation"]="Сломанная станция сохранения",
["DA_ItemLoot_SaveStation_Broken"]="Сломанная станция сохранения",
["DA_ItemLoot_Scifi_01"]="ЖК-монитор",
["DA_ItemLoot_SeaPole_A"]="Морская веха",
["DA_ItemLoot_Shark"]="Сломанная Акула",
["DA_ItemLoot_SmallBuoy"]="Буй",
["DA_ItemLoot_Statue_Augustus_Small"]="Август из Прима Порта",
["DA_ItemLoot_Statue_Comedy_Small"]="Мраморная статуя «Комедия»",
["DA_ItemLoot_Statue_Dancing_Small"]="Мраморная статуя «Танец»",
["DA_ItemLoot_Statue_Hope_Small"]="Мраморная статуя «Надежда»",
["DA_ItemLoot_Statue_Moses_Small"]="Моисей",
["DA_ItemLoot_Statue_Sebastiano_Small"]="Мраморная статуя «Себастьяно»",
["DA_ItemLoot_Statue_Vulcan_Small"]="Вулкан, бог кузни",
["DA_ItemLoot_SteelTubeA_New"]="Сломанная стальная труба",
["DA_ItemLoot_SteelTubeB"]="Стальная труба",
["DA_ItemLoot_StudyPlate"]="Учебная табличка",
["DA_ItemLoot_Swarm_Default"]="Сломанный Малыш",
["DA_ItemLoot_Swarm_Electric"]="Сломанная Милашка",
["DA_ItemLoot_Swarm_Night"]="Сломанная Ночная нематода",
["DA_ItemLoot_Tech_00"]="Сломанный кондиционер",
["DA_ItemLoot_Tech_01"]="Ржавые передающие антенны",
["DA_ItemLoot_Tech_02"]="Щиток автоматов",
["DA_ItemLoot_Tech_03"]="Промышленный щиток автоматов",
["DA_ItemLoot_Tech_04"]="Монитор",
["DA_ItemLoot_Tech_05"]="Компьютер",
["DA_ItemLoot_Tech_06"]="Принтер",
["DA_ItemLoot_Tech_07"]="Сломанный конденсатор",
["DA_ItemLoot_Tech_08"]="Кондиционер",
["DA_ItemLoot_Tech_09"]="Сломанная солнечная панель",
["DA_ItemLoot_Tech_10"]="Сломанная солнечная панель",
["DA_ItemLoot_Tech_11"]="Старый монитор",
["DA_ItemLoot_Tech_12"]="Компьютер",
["DA_ItemLoot_Tech_13"]="Пустой кинопроектор",
["DA_ItemLoot_Tech_14"]="Вилочный погрузчик",
["DA_ItemLoot_Tech_15"]="Кинопроектор",
["DA_ItemLoot_Tech_16"]="Клавиатура",
["DA_ItemLoot_Tech_17"]="Клавиатура",
["DA_ItemLoot_Tech_18"]="Клавиатура",
["DA_ItemLoot_Tech_Bed"]="Каркас отдыха",
["DA_ItemLoot_Teddy_01"]="Плюшевый мишка",
["DA_ItemLoot_Teddy_02"]="Плюшевый мишка",
["DA_ItemLoot_TireA"]="Судовой кранец",
["DA_ItemLoot_TireB"]="Резиновая шина",
["DA_ItemLoot_Tire_Small"]="Судовой кранец",
["DA_ItemLoot_TrashTrash"]="Офисное кресло",
["DA_ItemLoot_TrashTrash1"]="Офисный диван",
["DA_ItemLoot_TrashTrash10"]="Стул",
["DA_ItemLoot_TrashTrash11"]="Офисное кресло",
["DA_ItemLoot_TrashTrash12"]="Гитара",
["DA_ItemLoot_TrashTrash13"]="Стеклянная скамья",
["DA_ItemLoot_TrashTrash14"]="Стеклянный стол",
["DA_ItemLoot_TrashTrash15"]="Стул",
["DA_ItemLoot_TrashTrash16"]="Рабочий стол",
["DA_ItemLoot_TrashTrash18"]="Дорожный столбик",
["DA_ItemLoot_TrashTrash19"]="Диванная подушка",
["DA_ItemLoot_TrashTrash2"]="Офисный диван",
["DA_ItemLoot_TrashTrash20"]="Рабочий стол",
["DA_ItemLoot_TrashTrash21"]="Рабочий стол",
["DA_ItemLoot_TrashTrash22"]="Журнальный столик",
["DA_ItemLoot_TrashTrash23"]="Кресло",
["DA_ItemLoot_TrashTrash24"]="Пластиковая скамья",
["DA_ItemLoot_TrashTrash25"]="Пластиковая скамья",
["DA_ItemLoot_TrashTrash3"]="Вещмешок",
["DA_ItemLoot_TrashTrash4"]="Вещмешок",
["DA_ItemLoot_TrashTrash5"]="Вещмешок",
["DA_ItemLoot_TrashTrash6"]="Диванная подушка",
["DA_ItemLoot_TrashTrash7"]="Спальный мешок",
["DA_ItemLoot_TrashTrash8"]="Матрас",
["DA_ItemLoot_TrashTrash9"]="Спальный мешок",
["DA_ItemLoot_Trash_BunkBed_01"]="Двухъярусная кровать",
["DA_ItemLoot_Trash_BunkBed_02"]="Двухъярусная кровать",
["DA_ItemLoot_Trash_BunkBed_Bunker_01"]="Двухъярусная кровать",
["DA_ItemLoot_Trash_BunkBed_Bunker_02"]="Двухъярусная кровать",
["DA_ItemLoot_Trash_Cabinet"]="Шкаф",
["DA_ItemLoot_Trash_Couch_03"]="Офисный диван",
["DA_ItemLoot_Trash_Couch_04"]="Офисный диван",
["DA_ItemLoot_Trash_Depleted_Decoy"]="Пустая капсула приманки",
["DA_ItemLoot_Trash_KitchenStove"]="Кухонная плита",
["DA_ItemLoot_Trash_KitchenTable"]="Кухонный стол",
["DA_ItemLoot_Trash_Metal_Beam_03"]="Железная балка",
["DA_ItemLoot_Trash_Metal_Beam_04"]="Длинная железная балка",
["DA_ItemLoot_Trash_Metal_Box_01"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Box_02"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Cylinder_01"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Cylinder_02"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Cylinder_03"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Cylinder_04"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Cylinder_05"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Plate_01"]="Металлическая пластина",
["DA_ItemLoot_Trash_Metal_Stack_01"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Stack_02"]="Металлический хлам",
["DA_ItemLoot_Trash_Metal_Underwater_Scrap"]="Металлический хлам",
["DA_ItemLoot_Trash_Ore_Chromite"]="Хромитовая руда",
["DA_ItemLoot_Trash_Ore_Cobalt"]="Кобальтовая руда",
["DA_ItemLoot_Trash_Ore_Copper"]="Медная руда",
["DA_ItemLoot_Trash_Ore_CopperLarge"]="Медная руда",
["DA_ItemLoot_Trash_Ore_Gold"]="Золотая руда",
["DA_ItemLoot_Trash_Ore_Gold_Large"]="Золотая руда",
["DA_ItemLoot_Trash_Ore_Graphite"]="Графитовая руда",
["DA_ItemLoot_Trash_Ore_Hematite"]="Гематитовая руда",
["DA_ItemLoot_Trash_Ore_Iron"]="Железная руда",
["DA_ItemLoot_Trash_Ore_Iron_Large"]="Железная руда",
["DA_ItemLoot_Trash_Ore_Quantum_Crystal"]="Руда квантового кристалла",
["DA_ItemLoot_Trash_Ore_Quantum_Crystal_Large"]="Руда квантового кристалла",
["DA_ItemLoot_Trash_Ore_Rutile"]="Рутиловая руда",
["DA_ItemLoot_Trash_Ore_Titanium"]="Титановая руда",
["DA_ItemLoot_Trash_Ore_Titanium_Large"]="Титановая руда",
["DA_ItemLoot_Trash_RoomDivider_1m"]="Ширма",
["DA_ItemLoot_Trash_RoomDivider_2m"]="Ширма",
["DA_ItemLoot_Trash_Shelf_01"]="Полка",
["DA_ItemLoot_Trash_Shelf_02"]="Полка",
["DA_ItemLoot_Trash_Shelf_03"]="Полка",
["DA_ItemLoot_Trash_SmallTable_02"]="Журнальный столик",
["DA_ItemLoot_Trash_SmallTable_03"]="Журнальный столик",
["DA_ItemLoot_Trash_SmallTable_04"]="Журнальный столик",
["DA_ItemLoot_Trash_SofaChair_03"]="Офисный диван",
["DA_ItemLoot_Trash_SofaChair_04"]="Офисный диван",
["DA_ItemLoot_Trash_Washer"]="Шайба",
["DA_ItemLoot_TrashbinBio"]="Мусорный бак",
["DA_ItemLoot_TrashbinGlass"]="Мусорный бак",
["DA_ItemLoot_TrashbinPlastic"]="Мусорный бак",
["DA_ItemLoot_VitalStationA"]="Резиновая шина",
["DA_ItemLoot_VitalStationB"]="Резиновая шина",
["DA_ItemLoot_Wheelbarrow"]="Тачка",
["DA_Item_Adaptability_Module"]="Модуль адаптивности",
["DA_Item_Anna_Reconstruction_Unit_Switch"]="Блок реконструкции Анны",
["DA_Item_BoatExtension_HeliPad"]="Расширение лодки: гиропалуба",
["DA_Item_Buoy"]="Буй",
["DA_Item_Buoy_Electrical_Supplies"]="Буй",
["DA_Item_Buoy_Rocket"]="Буй",
["DA_Item_Cart"]="Тележка",
["DA_Item_Communication_Module"]="Модуль общения",
["DA_Item_ContinuityToken"]="Жетон преемственности",
["DA_Item_Creativity_Module"]="Модуль креативности",
["DA_Item_DieselEngineCylinder"]="Цилиндр дизельного двигателя",
["DA_Item_DieselEngineCylinder_Booster"]="Цилиндр дизеля: ускоритель",
["DA_Item_DieselEngineCylinder_CheatBooster"]="Цилиндр дизеля: суперускоритель",
["DA_Item_DieselEngineCylinder_Eco"]="Цилиндр дизеля: эко",
["DA_Item_DieselEngineCylinder_SuperBooster"]="Цилиндр дизеля: суперускоритель",
["DA_Item_Eden_FarmingBed_Small"]="Кровать «Элизиум» Atmos",
["DA_Item_ElectricEngineCylinder"]="Базовый цилиндр электродвигателя",
["DA_Item_ElectricEngineCylinder_Booster"]="Цилиндр электродвигателя: ускоритель",
["DA_Item_ElectricEngineCylinder_CheatBooster"]="Цилиндр электродвигателя: суперускоритель",
["DA_Item_ElectricEngineCylinder_Eco"]="Цилиндр электродвигателя: эко",
["DA_Item_ElectricEngineCylinder_SuperBooster"]="Цилиндр электродвигателя: суперускоритель",
["DA_Item_Empathy_Module"]="Модуль эмпатии",
["DA_Item_Equipment_Abyss_Glow"]="Свечение бездны",
["DA_Item_Equipment_DepthGlow"]="Глубинное свечение",
["DA_Item_Equipment_Glowstick"]="Светящаяся палочка",
["DA_Item_ExplosiveBarrel"]="Металлическая бочка",
["DA_Item_Farming_Bed"]="Кровать «Элизиум»",
["DA_Item_Farming_Bed_V2"]="Кровать «Элизиум» Atmos",
["DA_Item_FloorLight"]="Напольный светильник",
["DA_Item_HornBuildable"]="Эхо-рог",
["DA_Item_Human_Pod"]="Капсула Лазаря",
["DA_Item_InventoryContainerSmall"]="Durapack",
["DA_Item_InventoryContainerSocket"]="Контейнер с разъёмом",
["DA_Item_Ladder"]="Служебный модуль, уровень {Tier}",
["DA_Item_Leadership_Module"]="Модуль лидерства",
["DA_Item_Module_Array_1_DamagedPart"]="Антенный комплекс связи 1",
["DA_Item_Module_Array_2_DamagedPart"]="Антенный комплекс связи 2",
["DA_Item_Module_Array_3_DamagedPart"]="Антенный комплекс связи 3",
["DA_Item_Module_Array_4_DamagedPart"]="Антенный комплекс связи 4",
["DA_Item_Module_Barge"]="Лодка",
["DA_Item_Module_Biological_Survey_Tower_DamagedPart"]="Мультиспектральный датчик",
["DA_Item_Module_BoatCO2Exhaust"]="Выхлоп двигателя",
["DA_Item_Module_BoatSolarPanel"]="Солнечная панель для лодки",
["DA_Item_Module_Boat_Stabilizer"]="Выход заблокирован",
["DA_Item_Module_Boiler"]="Котёл FLO BH-60",
["DA_Item_Module_Boiler_Large"]="Котёл FLO BH-60",
["DA_Item_Module_CO2Tank_Large"]="Реакторный бак CO2",
["DA_Item_Module_CO2tank_Small"]="Бак CO2",
["DA_Item_Module_CareTaker"]="Смотритель",
["DA_Item_Module_Clonebay"]="Станция резервного копирования",
["DA_Item_Module_Communications_Array_DamagedPart"]="Антенный комплекс связи",
["DA_Item_Module_Compost"]="Почвокузня",
["DA_Item_Module_Compost_Mark2"]="Почвокузня Prime",
["DA_Item_Module_Dehumidifier"]="Производитель воды, уровень {Tier}",
["DA_Item_Module_DieselEngine"]="Дизельный двигатель",
["DA_Item_Module_DieselGenerator"]="Био: органика",
["DA_Item_Module_DistillationTower"]="&lt;b&gt;Inputs:&lt;/&gt; {this.InputsAsText()}\\r\\n&lt;b&gt;Outputs:&lt;/&gt; {this.OutputsAsText()}",
["DA_Item_Module_DoorConsole"]="Дверная консоль",
["DA_Item_Module_Door_PowerBox_DamagePart"]="Электрощиток",
["DA_Item_Module_Drone_Charger"]="Зарядная площадка дрона",
["DA_Item_Module_Dumpster"]="Переработчик предметов, уровень {Tier}",
["DA_Item_Module_EdenFrame"]="Модуль рамы Эдема",
["DA_Item_Module_ElectricEngine"]="Электродвигатель",
["DA_Item_Module_ElectricGenerator"]="Электрогенератор, уровень {Tier}",
["DA_Item_Module_Enhancer_Conservation_Coil"]="Сберегающая катушка",
["DA_Item_Module_Enhancer_Efficiency_Matrix"]="Матрица эффективности",
["DA_Item_Module_Enhancer_Entanglement_Lens"]="Линза запутанности",
["DA_Item_Module_Enhancer_Flash_Array"]="Вспышечная матрица",
["DA_Item_Module_Enhancer_Pulse_Timing_Regulator"]="Регулятор синхронизации импульсов",
["DA_Item_Module_Enhancer_Quantum_Duplicator"]="Квантовый дубликатор",
["DA_Item_Module_Enhancer_Resource_Optimizer"]="Оптимизатор ресурсов",
["DA_Item_Module_Enhancer_Voltage_Minimizer"]="Минимизатор напряжения",
["DA_Item_Module_ExtraLargeDieselTank"]="Большой дизельный бак",
["DA_Item_Module_ExtraLargePetrolTank"]="Большой бензобак",
["DA_Item_Module_Fabricator"]="Фабрикатор",
["DA_Item_Module_FillStation"]="Заправочная станция",
["DA_Item_Module_FoodProcessor"]="Кухонный комбайн",
["DA_Item_Module_Forklift"]="Погрузчик Donk-Lift 3200",
["DA_Item_Module_GridScan"]="PECO Grid Scan 2000",
["DA_Item_Module_GroundRecycler"]="Переработчик",
["DA_Item_Module_GroundSolarPanel"]="Электрогенератор, уровень {Tier}",
["DA_Item_Module_GyroCopter"]="Спасательный гироплан",
["DA_Item_Module_Heal_Station"]="Станция лечения",
["DA_Item_Module_Heater"]="Служебный модуль, уровень {Tier}",
["DA_Item_Module_Heater_Large"]="Зональный обогреватель FLO TH-30",
["DA_Item_Module_Heater_Medium"]="Комнатный обогреватель FLO TH-15",
["DA_Item_Module_Heater_Small"]="Локальный обогреватель FLO TH-5",
["DA_Item_Module_HydroTurbine"]="Гидротурбина",
["DA_Item_Module_JetSki"]="Курьерский глиссер CS-17",
["DA_Item_Module_LargeBattery"]="Большой аккумулятор",
["DA_Item_Module_LargeDieselTank"]="Дизельный бак",
["DA_Item_Module_LargeMethaneTank"]="Бак метана",
["DA_Item_Module_LargeO2tank"]="Кислородный бак",
["DA_Item_Module_LargeOilTank"]="Нефтяной бак",
["DA_Item_Module_LargePetrolTank"]="Бензобак",
["DA_Item_Module_LargePetrol_Reserve"]="Бензобак",
["DA_Item_Module_LargeSaltWaterTank"]="Бак солёной воды",
["DA_Item_Module_LargeWaterTank"]="Бак для воды",
["DA_Item_Module_LazarusRack_Location_Only"]="Стойка Лазаря",
["DA_Item_Module_Lightswitch"]="Выключатель",
["DA_Item_Module_Lightswitch_Maze"]="Я",
["DA_Item_Module_Loudspeaker"]="Громкоговоритель",
["DA_Item_Module_LoudspeakerWithScreen"]="Громкоговоритель",
["DA_Item_Module_MediumBattery"]="Средний аккумулятор",
["DA_Item_Module_MethaneExtractor"]="Подлёдный экстрактор FLO MX-5",
["DA_Item_Module_MovingPlatform"]="Промышленная платформа",
["DA_Item_Module_O2Generator"]="Служебный модуль, уровень {Tier}",
["DA_Item_Module_OilPump"]="Нефтяной насос",
["DA_Item_Module_PECOTerminal"]="Терминал PECO",
["DA_Item_Module_PoleSolarPanel"]="Электрогенератор, уровень {Tier}",
["DA_Item_Module_PoleSolarPaneltier3"]="Электрогенератор, уровень {Tier}",
["DA_Item_Module_PortableBattery"]="Бочка-аккумулятор",
["DA_Item_Module_PortableCO2Tank"]="Бочка CO2",
["DA_Item_Module_PortableCompost"]="Переносной компостер",
["DA_Item_Module_PortableDieselTank"]="Бочка дизеля",
["DA_Item_Module_PortableElectricGenerator"]="Электрогенератор, уровень {Tier}",
["DA_Item_Module_PortableMethaneTank"]="Бочка метана",
["DA_Item_Module_PortableO2Generator"]="Служебный модуль, уровень {Tier}",
["DA_Item_Module_PortableO2tank"]="Бочка кислорода",
["DA_Item_Module_PortableOilTank"]="Бочка нефти",
["DA_Item_Module_PortablePetrolGenerator"]="Био: органика",
["DA_Item_Module_PortablePetrolTank"]="Бочка бензина",
["DA_Item_Module_PortableSaltWaterTank"]="Бочка солёной воды",
["DA_Item_Module_PortableWaterTank"]="Бочка пресной воды",
["DA_Item_Module_PortalBattery"]="Передаточный шлюз",
["DA_Item_Module_PortalBattery_Testing"]="Контейнер ресурсов, уровень {Tier}",
["DA_Item_Module_PortalConsole"]="Терминал передаточного шлюза",
["DA_Item_Module_Recycler"]="Переработчик",
["DA_Item_Module_Rocket"]="MOSES — ракетная система",
["DA_Item_Module_RoomOutlet"]="Розетка",
["DA_Item_Module_RoomOutlet_Starting_Hangar"]="Розетка",
["DA_Item_Module_Scoreboard"]="Табло",
["DA_Item_Module_Security_Camera"]="Камера наблюдения",
["DA_Item_Module_Sonar"]="Выход заблокирован",
["DA_Item_Module_Sonar_Upgrade_V1"]="Модуль Deep Scan-500",
["DA_Item_Module_Uplink"]="Модуль связи",
["DA_Item_Module_Vacuum"]="Служебный модуль, уровень {Tier}",
["DA_Item_Module_WaterPump"]="Водяной насос",
["DA_Item_Module_WaterPump_Left"]="Водяной насос",
["DA_Item_Module_WaterPurifier"]="Служебный модуль, уровень {Tier}",
["DA_Item_Module_WindTurbine"]="Ветрогенератор, уровень {Tier}",
["DA_Item_Module_WindTurbineMedium"]="Ветрогенератор, уровень {Tier}",
["DA_Item_Module_WindTurbine_Small"]="Ветрогенератор, уровень {Tier}",
["DA_Item_Module_Workbench"]="Верстак",
["DA_Item_PetrolEngineCylinder"]="Цилиндр бензинового двигателя",
["DA_Item_PetrolEngineCylinder_Booster"]="Цилиндр бензинового двигателя: ускоритель",
["DA_Item_PetrolEngineCylinder_Eco"]="Цилиндр бензинового двигателя: эко",
["DA_Item_PetrolEngineCylinder_SuperBooster"]="Цилиндр бензинового двигателя: суперускоритель",
["DA_Item_PlayerBoxLarge"]="FortiHold",
["DA_Item_PlayerBoxMedium"]="StorTite",
["DA_Item_PlayerBoxSmall"]="Durapack",
["DA_Item_PlayerBoxSmart"]="FortiSmart",
["DA_Item_PoleLight"]="Простой торшер",
["DA_Item_PoleLight_2"]="Улучшенный торшер",
["DA_Item_PoleLight_3"]="Торшер 360",
["DA_Item_PoleLight_4"]="Двойной торшер",
["DA_Item_RocketCapsule"]="Модуль полезной нагрузки ракеты",
["DA_Item_RocketRewardBox"]="Durapack",
["DA_Item_SUModule_BatterySmall"]="Малый аккумулятор",
["DA_Item_SUModule_DieselSmall"]="Малая канистра дизеля",
["DA_Item_SUModule_FreshWaterSmall"]="Малая ёмкость пресной воды",
["DA_Item_SUModule_MethaneSmall"]="Малый баллон метана",
["DA_Item_SUModule_OxygenSmall"]="Малый кислородный баллон",
["DA_Item_SUModule_PetrolSmall"]="Малая канистра бензина",
["DA_Item_SU_Module_BatteryLid"]="Пустая крышка аккумулятора",
["DA_Item_SU_Module_DieselLid"]="Крышка пустой канистры для дизеля",
["DA_Item_SU_Module_FreshWaterLid"]="Крышка пустой ёмкости для воды",
["DA_Item_SU_Module_OxygenLid"]="Крышка пустого кислородного баллона",
["DA_Item_SU_Module_PetrolLid"]="Крышка пустой канистры для бензина",
["DA_Item_SaussureaLanicep"]="MEAN_AND_FRONT",
["DA_Item_SeaMine"]="Морская мина",
["DA_Item_ShippingContainer"]="Морской контейнер",
["DA_Item_Shipping_Container_A"]="Морской контейнер",
["DA_Item_Shipping_Container_A_Angle"]="Морской контейнер",
["DA_Item_Shipping_Container_A_Vert"]="Морской контейнер",
["DA_Item_Shipping_Container_B"]="Морской контейнер",
["DA_Item_Shipping_Container_B_Angle"]="Морской контейнер",
["DA_Item_Shipping_Container_B_Vert"]="Морской контейнер",
["DA_Item_Shipping_Container_C"]="Морской контейнер",
["DA_Item_Shipping_Container_C_Angle"]="Морской контейнер",
["DA_Item_Shipping_Container_C_Vert"]="Морской контейнер",
["DA_Item_Shipping_Container_D"]="Морской контейнер",
["DA_Item_Shipping_Container_D_Angle"]="Морской контейнер",
["DA_Item_Shipping_Container_D_Vert"]="Морской контейнер",
["DA_Item_TreeFruit_Apple"]="Яблоко",
["DA_Item_TreeFruit_Pear"]="Дитя сада",
["DA_Item_Wall_Extender"]="Удлинитель кабеля",
["DA_Item_Wisdom_Module"]="Модуль мудрости",
["DA_Leader_sound_maker2"]="Звуковой маяк лидера",
["DA_Material_Aluminium"]="Алюминий",
["DA_Material_Bio_Dark"]="Био: тёмное",
["DA_Material_Bio_Flesh"]="Био: плоть",
["DA_Material_Bio_Light"]="Био: светлое",
["DA_Material_Bio_Organic"]="Био: органика",
["DA_Material_Bio_SeaWeed"]="Био: водоросли",
["DA_Material_Bio_Waste"]="Биоотходы",
["DA_Material_CarbonFiber"]="Углеволокно",
["DA_Material_Cardboard"]="Картон",
["DA_Material_Copper"]="Медь",
["DA_Material_Fabric"]="Ткань",
["DA_Material_Food_Bioregulator"]="Биорегулятор",
["DA_Material_Food_Calcium"]="Кальций",
["DA_Material_Food_Carbohydrate"]="Углеводы",
["DA_Material_Food_Fat"]="Жиры",
["DA_Material_Food_Human_Growth_Hormone"]="Синтетический гормон роста",
["DA_Material_Food_MitochondrialAmplifier"]="Митохондриальный усилитель",
["DA_Material_Food_Nanite_Nutrient"]="Нанитовое питание",
["DA_Material_Food_Omega-3"]="Омега-3",
["DA_Material_Food_Protein"]="Белок",
["DA_Material_Food_Vitamind"]="Витамин D",
["DA_Material_Glass"]="Стекло",
["DA_Material_Gold"]="Золото",
["DA_Material_Graphene"]="Графен",
["DA_Material_Iron"]="Железо",
["DA_Material_Marble"]="Мрамор",
["DA_Material_Nanotubes"]="Нанотрубки",
["DA_Material_Neutronium"]="Нейтроний",
["DA_Material_PlasmaGel"]="Плазменный гель",
["DA_Material_Plastic"]="Пластик",
["DA_Material_Polycarbonate"]="Поликарбонат",
["DA_Material_Polyurethane"]="Полиуретан",
["DA_Material_QuantumCrystal"]="Квантовый кристалл",
["DA_Material_Rubber"]="Резина",
["DA_Material_Silicon"]="Кремний",
["DA_Material_StainlessSteel"]="Нержавеющая сталь",
["DA_Material_Titanium"]="Титан",
["DA_Memory_Anna_Echo"]="Эхо Анны",
["DA_Memory_Aron"]="Будущее без него",
["DA_Memory_AshNotebook"]="Блокнот Эша",
["DA_Memory_BasketBall"]="Баскетбольный мяч",
["DA_Memory_BasketBall_Blue"]="Баскетбольный мяч",
["DA_Memory_Board_Game2"]="Настольная игра",
["DA_Memory_Books_Encyclopedia"]="Энциклопедия",
["DA_Memory_Books_FirstAid"]="Аптечка",
["DA_Memory_Books_Meditation"]="Медитация",
["DA_Memory_Books_Programming"]="Руководство по программированию",
["DA_Memory_Books_Sudoku"]="Книга судоку",
["DA_Memory_Books_SunTzu"]="Искусство войны",
["DA_Memory_Books_Tommy"]="Где Томми",
["DA_Memory_BowlingBall"]="Шар для боулинга",
["DA_Memory_BowlingPin"]="Кегля",
["DA_Memory_Calculator"]="Калькулятор",
["DA_Memory_Camera"]="Фотоаппарат",
["DA_Memory_CareDirective"]="Жетон клятвы",
["DA_Memory_Compass"]="Компас",
["DA_Memory_CoordinatePainter"]="Маркер координат",
["DA_Memory_Crayon"]="Мелок",
["DA_Memory_Dolly"]="Тележка-платформа",
["DA_Memory_Drawings_Biology"]="Заметки по биологии",
["DA_Memory_Drawings_Blueprints"]="Чертежи",
["DA_Memory_Drawings_Cards"]="Карты",
["DA_Memory_Drawings_Diagrams"]="Инструкция по сборке",
["DA_Memory_Drawings_Kids"]="Маленькое произведение искусства",
["DA_Memory_Drawings_Letters"]="Любовные письма",
["DA_Memory_Drawings_Logs"]="Журнал командира",
["DA_Memory_Drawings_MCogni"]="Когнитивные карты",
["DA_Memory_Drawings_MSurvival"]="Схемы выживания",
["DA_Memory_Drawings_Maps"]="Карты местности",
["DA_Memory_Drawings_Music"]="Ноты",
["DA_Memory_Drawings_Newspapers"]="Сводка новостей",
["DA_Memory_Drawings_Notes"]="Путевой дневник",
["DA_Memory_Drawings_Photos"]="Фотожурнал",
["DA_Memory_Drawings_Plans"]="Планы",
["DA_Memory_Drawings_SPhotos"]="Фото выживания",
["DA_Memory_Encyclopedia2"]="Энциклопедия",
["DA_Memory_Family_Photos"]="Семейные фото",
["DA_Memory_Guitar"]="Гитара",
["DA_Memory_LP_Record"]="Виниловая пластинка",
["DA_Memory_LifeJacket"]="Спасательный жилет",
["DA_Memory_MagnetVHS2"]="Магнитная катушка-барабан",
["DA_Memory_Mirror"]="Зеркало",
["DA_Memory_MysteryBox"]="Таинственная коробка",
["DA_Memory_Piano2"]="Клавишная панель",
["DA_Memory_PigHorn"]="Свиной голосовой интерфейс",
["DA_Memory_Plushy_Shark2"]="Плюшевая акула",
["DA_Memory_SheetMusic"]="Ноты",
["DA_Memory_Shoes"]="Обувь",
["DA_Memory_SmallTree2"]="Маленькое дерево",
["DA_Memory_StarChildMemory"]="Звёздное дитя",
["DA_Memory_Stopwatch"]="Секундомер",
["DA_Memory_Survival_photos"]="Фото выживания",
["DA_Memory_Toy"]="Томми",
["DA_Memory_Toy_3"]="Игрушечный грузовик",
["DA_Memory_Training_Cassete"]="Обучающая кассета",
["DA_Memory_VHS_Tape"]="Винил",
["DA_Memory_Workshop_Manual2"]="Руководство мастерской",
["DA_Metal_Scraps"]="Металлолом",
["DA_Metal_Trash_00"]="Металлическая накладка",
["DA_Metal_Trash_01"]="Сломанное металлическое соединение",
["DA_Metal_Trash_02"]="Ржавый металлический шарнир",
["DA_Metal_Trash_03"]="Сломанный клапан",
["DA_Metal_Trash_04"]="Болтовая заглушка трубы",
["DA_Metal_Trash_05"]="Металлический кронштейн",
["DA_Metal_Trash_06"]="Сломанный металлический шарнир",
["DA_Metal_Trash_07"]="Металлический уголок",
["DA_Metal_Trash_08"]="Металлическая деталь",
["DA_Metal_Trash_09"]="Металлический Антикитерский механизм",
["DA_Metal_Trash_10"]="Сломанный металлический рычаг",
["DA_Metal_Trash_11"]="Задняя панель посудомойки",
["DA_Metal_Trash_12"]="Ржавый трубный соединитель",
["DA_Metal_Trash_13"]="Деталь двигателя V8",
["DA_Metal_Trash_14"]="Крышка вентиляции",
["DA_Metal_Trash_15"]="Крышка вентиляции",
["DA_Metal_Trash_16"]="Сломанный щиток автоматов",
["DA_Metal_Trash_17"]="Уплотнитель трубы",
["DA_Metal_Trash_18"]="Металлическая труба",
["DA_Metal_Trash_19"]="Ржавый электродвигатель",
["DA_Metal_Trash_20"]="Прокладки двигателя",
["DA_Metal_Trash_21"]="Сломанный катализатор",
["DA_Metal_Trash_22"]="Металлический фитинг",
["DA_Metal_Trash_23"]="Металлический соединитель",
["DA_Module_Actuator_Electricity"]="Электропривод",
["DA_Module_Data_Port"]="Порт данных",
["DA_Module_Gate_Electricity"]="Транзистор",
["DA_Module_Level_Sensor_Electricity"]="Электрический датчик уровня",
["DA_Module_Logic_Gate_Electricity"]="Электрический логический вентиль",
["DA_Module_WallSocket_Electric"]="Настенная электророзетка",
["DA_Module_WallSocket_Fuel"]="Настенный топливный разъём",
["DA_Module_WallSocket_Gas"]="Настенный газовый разъём",
["DA_Module_WallSocket_Water"]="Настенный водяной разъём",
["DA_Module_WirelessResourceTransmitter"]="Беспроводной передатчик ресурсов",
["DA_Module_WirelessResourceTransmitter_Socket_Electricity"]="Беспроводная электророзетка",
["DA_Mooring_Socket"]="Швартовый разъём",
["DA_Paint_Canada"]="По умолчанию",
["DA_Paint_Catalonia"]="По умолчанию",
["DA_Paint_Circus"]="По умолчанию",
["DA_Paint_ComicMonster"]="По умолчанию",
["DA_Paint_DinoNite"]="По умолчанию",
["DA_Paint_Dragon"]="По умолчанию",
["DA_Paint_Electric"]="По умолчанию",
["DA_Paint_ExoBuilt"]="По умолчанию",
["DA_Paint_Flames"]="По умолчанию",
["DA_Paint_Flower"]="По умолчанию",
["DA_Paint_Fossil"]="По умолчанию",
["DA_Paint_France"]="По умолчанию",
["DA_Paint_FutureNow"]="По умолчанию",
["DA_Paint_Gaudi"]="По умолчанию",
["DA_Paint_Holland"]="По умолчанию",
["DA_Paint_Italy"]="По умолчанию",
["DA_Paint_Jungle"]="По умолчанию",
["DA_Paint_Kids"]="По умолчанию",
["DA_Paint_LifeGuard"]="По умолчанию",
["DA_Paint_Mermaid"]="По умолчанию",
["DA_Paint_Moses"]="По умолчанию",
["DA_Paint_Octopus"]="По умолчанию",
["DA_Paint_Octopus2"]="По умолчанию",
["DA_Paint_OldTimey"]="По умолчанию",
["DA_Paint_Pirate"]="По умолчанию",
["DA_Paint_Psychodelia"]="По умолчанию",
["DA_Paint_Puzzle"]="По умолчанию",
["DA_Paint_Razzle"]="По умолчанию",
["DA_Paint_Rebel"]="По умолчанию",
["DA_Paint_RustGraffiti"]="По умолчанию",
["DA_Paint_Sandman"]="По умолчанию",
["DA_Paint_Skull"]="По умолчанию",
["DA_Paint_Skull2"]="По умолчанию",
["DA_Paint_Suomi"]="По умолчанию",
["DA_Paint_Undersea"]="По умолчанию",
["DA_Paint_Viking"]="По умолчанию",
["DA_Paint_WallArt"]="По умолчанию",
["DA_Part_AI"]="Реактивное ядро",
["DA_Part_AdvancedAlloyMesh"]="Улучшенная сплавная сетка",
["DA_Part_AlloyFrame"]="Каркас из сплава",
["DA_Part_BatteryCell"]="Аккумуляторная ячейка",
["DA_Part_CompressionPump"]="Компрессорный насос",
["DA_Part_ConduitWiring"]="Проводка в кабель-канале",
["DA_Part_ConnectorPorts"]="Порты разъёмов",
["DA_Part_ControlKnobsButtons"]="Ручки и кнопки управления",
["DA_Part_CoolingRadiator"]="Радиатор охлаждения",
["DA_Part_CoolingSystem"]="Система охлаждения",
["DA_Part_DataStorageChip"]="Чип хранения данных",
["DA_Part_DisplayScreen"]="Экран",
["DA_Part_DurablePlasticCasing"]="Пластиковый корпус",
["DA_Part_FilteringSystem"]="Система фильтрации",
["DA_Part_Grenade_Ignition"]="Запал гранаты",
["DA_Part_IsotopeStabilizer"]="Стабилизатор изотопов",
["DA_Part_LogicChip"]="Логический чип",
["DA_Part_MagneticCoil"]="Магнитная катушка",
["DA_Part_NanoFabricMesh"]="Наносетка",
["DA_Part_OpticalLens"]="Оптическая линза",
["DA_Part_PowerCore"]="Энергоядро",
["DA_Part_ReactiveCore"]="Реактивное ядро",
["DA_Part_SolarCells"]="Солнечный элемент",
["DA_Part_StorageCylinder"]="Цилиндр хранения",
["DA_Part_StorageMatrix"]="Матрица хранения",
["DA_Part_TurbineBlade"]="Лопасть турбины",
["DA_Pigment_Carbon_Black"]="Технический углерод",
["DA_Pigment_Chromium_Oxide_Green"]="Зелёный оксид хрома",
["DA_Pigment_Cobalt_Aluminate_Blue"]="Синий алюминат кобальта",
["DA_Pigment_Iron_Oxide_Red"]="Красный оксид железа",
["DA_Pigment_Titanium_Dioxide_White"]="Белый диоксид титана",
["DA_Plastic_Scraps"]="Пластиковый лом",
["DA_Prop_AdaptabilityModule_Scannable"]="Модуль адаптивности",
["DA_Prop_Aluminium_Plate"]="Алюминиевая пластина",
["DA_Prop_BarrelMetal"]="Металлическая канистра",
["DA_Prop_BarrelMetal_B"]="Металлическая бочка",
["DA_Prop_BarrelMetal_Rusty_A"]="Ржавая бочка",
["DA_Prop_BarrelMetal_Rusty_B"]="Ржавая бочка",
["DA_Prop_Bollard"]="Дорожный столбик",
["DA_Prop_Bollard_Slippery"]="Предупреждающий знак",
["DA_Prop_Bollard_Traffic"]="Дорожный столбик",
["DA_Prop_Boom_Box"]="Дека восстановления данных",
["DA_Prop_Brass_Pipe"]="Металлическая труба",
["DA_Prop_Broken_Display"]="Сломанный дисплей",
["DA_Prop_BulkPrototypeBlueprint"]="Чертёж большого прототипа",
["DA_Prop_Ceramic_Container"]="Металлический контейнер",
["DA_Prop_Coffee_Kettle"]="Кофейник",
["DA_Prop_Communication_Module_Scannable"]="Модуль общения",
["DA_Prop_Continuity_Token_Scannable"]="Жетон преемственности",
["DA_Prop_ControlRoom_Table_02"]="Стол пункта управления",
["DA_Prop_ControlRoom_Table_04"]="Угловой стол пункта управления",
["DA_Prop_Creativity_Module_Scannable"]="Модуль креативности",
["DA_Prop_EdenModel"]="Макет проекта «Эдем»",
["DA_Prop_Empathy_Module_Scannable"]="Модуль эмпатии",
["DA_Prop_ForkliftPallet"]="Поддон Donk",
["DA_Prop_Fryingpan"]="Сковорода",
["DA_Prop_GyroBlueprintA"]="Чертёж спасательного гироплана: рама",
["DA_Prop_GyroBlueprintB"]="Чертёж спасательного гироплана: ротор",
["DA_Prop_GyroBlueprintC"]="Чертёж спасательного гироплана: двигатель",
["DA_Prop_Gyropad_BoatExtensionBP"]="Чертёж расширения лодки: гиропалуба",
["DA_Prop_Gyropad_Dumpster_Blades_BP"]="Чертёж лезвий восстанавливающей дробилки",
["DA_Prop_Gyropad_Dumpster_Body_BP"]="Чертёж корпуса восстанавливающей дробилки",
["DA_Prop_Hammer"]="Молоток",
["DA_Prop_Iron_Beam_Long"]="Длинная железная балка",
["DA_Prop_Iron_Beam_Medium"]="Короткая железная балка",
["DA_Prop_Iron_Plate_Large"]="Большая железная пластина",
["DA_Prop_Kettle"]="Чайник",
["DA_Prop_LargeCrate"]="Большая коробка",
["DA_Prop_Leadership_Module_Scannable"]="Модуль лидерства",
["DA_Prop_Nixie_Tube_VarA"]="Силовой триод 336",
["DA_Prop_Nixie_Tube_VarB"]="Силовой триод 437",
["DA_Prop_Nixie_Tube_VarC"]="Силовой триод 268",
["DA_Prop_Nixie_Tube_VarD"]="Силовой триод 108",
["DA_Prop_OilCan"]="Маслёнка",
["DA_Prop_OldLamp"]="Искусственная лампа",
["DA_Prop_PLasticDinnerTable"]="Искусственный стол",
["DA_Prop_PLasticWoodenBench"]="Искусственная скамья",
["DA_Prop_PLasticWoodenChair"]="Искусственный стул",
["DA_Prop_PLasticWoodenTable"]="Искусственный широкий стол",
["DA_Prop_PLasticWoodenTableSmall"]="Искусственный письменный стол",
["DA_Prop_Pan"]="Кастрюля",
["DA_Prop_PhotodronePlus"]="Корпус фотодрона Longwatch",
["DA_Prop_PlasticPallet"]="Пластиковый поддон",
["DA_Prop_PlasticPalletB"]="Пластиковый поддон",
["DA_Prop_PortableContainerBlueprint"]="Чертёж прототипа бочки",
["DA_Prop_Pot"]="Горшок",
["DA_Prop_Rocket_Nozzle"]="Сопло ракеты",
["DA_Prop_Shelf_Wall_Small"]="Маленькая настенная полка",
["DA_Prop_SmallBox"]="Маленькая коробка",
["DA_Prop_Tire_Large"]="Резиновая шина",
["DA_Prop_Tire_Small"]="Резиновая шина",
["DA_Prop_VentilationPlate_ExtraSmall"]="Пластина вентиляции",
["DA_Prop_VentilationPlate_Small"]="Пластина вентиляции",
["DA_Prop_Wisdom_Module_Scannable"]="Модуль мудрости",
["DA_Prop_WorkTable"]="Рабочий стол",
["DA_Quantum_Crystal_Nugget"]="Самородок квантового кристалла",
["DA_Rock_Single_Extra_Large"]="Валун",
["DA_Rock_Single_Extra_Large2"]="Валун",
["DA_Rock_Single_Extra_Large3"]="Большой камень",
["DA_Rock_Single_Large"]="Большой камень",
["DA_Rock_Single_Medium"]="Камень",
["DA_Rock_Single_Small"]="Камень",
["DA_Rock_Single_Tiny"]="Камень",
["DA_Rubber_Scraps"]="Резиновый лом",
["DA_Rutile_Nugget"]="Самородок рутила",
["DA_SeamineCore"]="Ядро морской мины",
["DA_Seed_AleppoPine"]="Семя алеппской сосны «Элизиум»",
["DA_Seed_Apple"]="Яблоня",
["DA_Seed_Apple_Old"]="Семя яблони",
["DA_Seed_Bamboo"]="Бамбук",
["DA_Seed_Birch"]="Семя берёзы «Элизиум»",
["DA_Seed_CherryTree"]="Семя вишни «Элизиум»",
["DA_Seed_Coffee"]="Семя сада",
["DA_Seed_Corn"]="Семена кукурузы",
["DA_Seed_Pine"]="Сосна",
["DA_Seed_Potato"]="Семенной картофель",
["DA_Seed_RoseBush"]="Розовый куст",
["DA_Seed_Truffle"]="Споры трюфелей",
["DA_Seed_Wheat"]="Семена пшеницы",
["DA_Tech_Scraps"]="Технический лом",
["DA_Test_Paint_1"]="По умолчанию",
["DA_Test_Paint_2"]="По умолчанию",
["DA_Test_Paint_3"]="По умолчанию",
["DA_Titanium_Nugget"]="Самородок титана",
["DA_Trash_CardboardBoxA_01"]="Посылочная коробка",
["DA_Trash_CardboardBoxA_02"]="Посылочная коробка",
["DA_Trash_CardboardBoxA_03"]="Посылочная коробка",
["DA_Trash_CardboardBoxA_04"]="Посылочная коробка",
["DA_Trash_DiscardedFabrics"]="Выброшенная ткань",
["DA_Trash_ElectronicParts"]="Сломанный жёсткий диск",
["DA_Trash_GlassTrash"]="Стеклянный мусор",
["DA_Trash_SUModule_Battery_Small"]="Контейнер",
["DA_Trash_SUModule_Diesel_Small"]="Пустая канистра для дизеля",
["DA_Trash_SUModule_FreshWater_Small"]="Пустая ёмкость для воды",
["DA_Trash_SUModule_Methane_Small"]="Контейнер",
["DA_Trash_SUModule_Oxygen_Small"]="Пустой кислородный баллон",
["DA_Trash_SUModule_Petrol_Small"]="Пустая канистра для бензина",
["DA_Trash_Tech_00"]="Сломанный игровой автомат",
["DA_Trash_Tech_01"]="Сломанное беспроводное устройство",
["DA_Trash_Tech_02"]="Сломанный дисковод",
["DA_Trash_Tech_05"]="Изношенная бобина плёнки",
["DA_Trash_Tech_06"]="Использованный воздушный фильтр",
["DA_Trash_Trash_00"]="Пластиковый ящик",
["DA_Trash_Trash_01"]="Сломанная вентиляция",
["DA_Trash_Trash_02"]="Использованная канистра масла",
["DA_Trash_Trash_03"]="Использованная канистра масла",
["DA_Trash_Trash_04"]="Пустая бутылка",
["DA_Trash_Trash_05"]="Крышка из твёрдого пластика",
["DA_Trash_Trash_06"]="Электрические провода",
["DA_Trash_Trash_07"]="Мешок с мусором",
["DA_Trash_Trash_08"]="Спутанные провода",
["DA_Trash_Trash_09"]="Спутанные провода",
["DA_Trash_Trash_10"]="Спутанные провода",
["DA_Trash_Trash_11"]="Зачищенные провода",
["DA_Trash_Trash_13"]="Мусорный мешок",
["DA_Trash_Wires"]="Провода",
["DA_Trash_WrappedGeneralTrash"]="Упакованный мусор",
["DA_Ultra_Tech_Scrap"]="Ультратехнологичный лом",
["DA_Weapon_Attachment_Back_IronSight"]="Задний механический прицел",
["DA_Weapon_Attachment_Barrel_Breacher"]="Штурмовой ствол",
["DA_Weapon_Attachment_Barrel_Extender"]="Удлинённый ствол",
["DA_Weapon_Attachment_Barrel_Stabilizer"]="Стабилизирующий ствол",
["DA_Weapon_Attachment_Barrel_Supressor"]="Ствол с глушителем",
["DA_Weapon_Attachment_Cassette_A"]="Поп-метал, т. 1",
["DA_Weapon_Attachment_Cassette_B"]="Лучшие праздничные песни 90-х, т. 21",
["DA_Weapon_Attachment_FlashLight"]="Фонарик",
["DA_Weapon_Attachment_IronSight"]="Механический прицел",
["DA_Weapon_Attachment_Laser"]="Лазерный прицел",
["DA_Weapon_Attachment_Magazine_127_5"]="Магазин BMG на 5 патронов",
["DA_Weapon_Attachment_Magazine_762_30"]="Винтовочный магазин на 30 патронов",
["DA_Weapon_Attachment_Magazine_900_100"]="Пистолетный магазин на 100 патронов",
["DA_Weapon_Attachment_Magazine_900_20"]="Пистолетный магазин на 20 патронов",
["DA_Weapon_Attachment_Magazine_900_8"]="Пистолетный магазин на 12 патронов",
["DA_Weapon_Attachment_ResourceDisplay"]="Индикатор ресурса",
["DA_Weapon_Attachment_Sight_Optical"]="Оптический прицел",
["DA_Weapon_Attachment_Sight_RedDot"]="Коллиматорный прицел",
["DA_Weapon_BoltGun"]="Болтовая винтовка",
["DA_Weapon_BoltGun_Pistol"]="Болтовой пистолет",
["DA_Weapon_BoltGun_Sniper"]="Болтовая снайперская винтовка",
["DA_Weapon_ElectricPistol"]="Электропистолет",
["DA_Weapon_ElectricRifle"]="Электровинтовка",
["DA_Weapon_Flamethrower"]="Огнемёт",
["DA_Weapon_FlamethrowerPistol"]="Пистолет-огнемёт",
["DA_Weapon_GrenadeElectric"]="Электрическая граната",
["DA_Weapon_GrenadeElectricBig"]="Большая электрическая взрывчатка",
["DA_Weapon_GrenadeOxygen"]="Кислородная сфера",
["DA_Weapon_GrenadeOxygenBig"]="Большая кислородная взрывчатка",
["DA_Weapon_GrenadePetrol"]="Бензиновая граната",
["DA_Weapon_GrenadePetrolBig"]="Большая зажигательная граната",
["DA_Weapon_Grenade_Decoy"]="Капсула с приманкой",
["DA_Weapon_Grenade_Swarm_Sweetheart"]="Дружелюбная Милашка",
["DA_Weapon_Petrol_Grinder"]="Разборщик «Носорог»",
["DA_Wire_Scraps"]="Обрывки проводов",
}
-- Player-specific movement from the original FOX_BLACK table, adapted to the local game build.
do
local P=TLC.P11
local B={vtable=0xA3E6908,slot=0xA3E6D08,tick=0x5EEBF60,offset=0x297E320,ladder=0x59E3180}
local tickBytes='40 55 53 56 57 41 56 41 57 48 8D AC 24 A8 FE FF FF 48 81 EC 58 02 00 00 0F 29 B4 24 40 02 00 00 48 8B 05 79 1D E9 05 48 33 C4 48 89 85 30 01 00 00 48 8B B9 A8 00 00 00'
local addBytes='48 83 EC 78 0F 10 89 10 02 00 00 0F 10 91 20 02 00 00 0F 28 C1 F2 0F 58 02 F2 0F 58 52 10 0F B6 84 24 A0 00 00 00 66 0F 15 C9 F2 0F 58 4A 08 48 8D 54 24 30 F2 0F 11 44 24 30 F2 0F 11 54 24 40 88 44 24 20 F2 0F 11 4C 24 38 E8 31 43 02 00 48 83 C4 78 C3'
local ladderBytes='48 8B 42 20 45 33 C9 48 85 C0 41 0F 95 C1 4C 03 C8 4C 89 4A 20 0F B6 81 C0 0E 00 00 41 88 00 C3'
local function checkBytes(a,s)
 local v=readBytes(a,(#s+1)//3,true);assert(type(v)=='table','Не удалось прочитать код перемещения')
 local i=0;for x in s:gmatch('%x%x') do i=i+1;assert(v[i]==tonumber(x,16),'Изменился код перемещения в игре') end
end
local function link(o,k,w,expected)
 local a,s=TLC.refOffset(o,k);assert(a==expected and s==w,'Изменилось поле игры: '..k);return o+a
end
local function ident(o)
 local ok,entry=TLC.valid(o);assert(ok and entry,'Объект движения недоступен')
 local serial=readInteger(entry+16);assert(serial~=nil)
 return {o=o,e=entry,s=serial,idx=readInteger(o+12),name=readInteger(o+24),cls=readQword(o+16)}
end
local function still(id)
 local ok,e=TLC.valid(id.o);return ok and e==id.e and id.s==readInteger(e+16) and id.idx==readInteger(id.o+12) and id.cls==readQword(id.o+16) and id.name==readInteger(id.o+24)
end
local function paused(fn)
 local was=isPaused();if not was then pause() end
 local ok,v=pcall(function()assert(isPaused(),'Не удалось приостановить игру для смены режима');return fn()end)
 if not was then unpause() end
 if not ok then error(v,0) end;return v
end
local function exchange(slot,old,new)
 assert(slot%8==0 and readQword(slot)==old,'Слот перемещения уже изменён. Другая таблица активна')
 -- Only the aligned .rdata slot changes while the game is paused. No instruction is overwritten.
 local aa=('%X:\ndq %X'):format(slot,new);local ok,e=autoAssemble(aa);assert(ok,tostring(e or 'Не удалось изменить слот перемещения'))
 assert(readQword(slot)==new,'Не удалось подтвердить переключение перемещения')
end
local function build(b)
 local txt=([==[
alloc(tlc11_nc_page,2000,%X)
registersymbol(tlc11_nc_page)
label(nc11_data)
registersymbol(nc11_data)
label(nc11_original)
label(nc11_offset)
label(nc11_original_path)
label(nc11_done)
label(nc11_vector)
tlc11_nc_page:
pushfq
push rax
push rcx
push rdx
push r8
push r9
push r10
push r11
sub rsp,88
movdqu [rsp+70],xmm1
mov r11,rcx
cmp rcx,[nc11_data+8]
jne nc11_original_path
mov r10,[rcx+A8]
test r10,r10
je nc11_original_path
cmp r10,[nc11_data]
jne nc11_original_path
mov rax,[nc11_data+18]
test rax,rax
je nc11_original_path
cmp [rax+8],r10
jne nc11_original_path
mov edx,[rax+10]
cmp edx,[nc11_data+20]
jne nc11_original_path
mov rax,[nc11_data+28]
cmp [rax+8],r11
jne nc11_original_path
mov edx,[rax+10]
cmp edx,[nc11_data+30]
jne nc11_original_path
mov rdx,[r10+1B8]
cmp rdx,[nc11_data+10]
jne nc11_original_path
mov rax,[nc11_data+38]
cmp [rax+8],rdx
jne nc11_original_path
mov ecx,[rax+10]
cmp ecx,[nc11_data+40]
jne nc11_original_path
test dword ptr [r10+8],18010
jne nc11_original_path
test dword ptr [r11+8],18010
jne nc11_original_path
test dword ptr [rdx+8],18010
jne nc11_original_path
xorps xmm0,xmm0
ucomiss xmm1,xmm0
jbe nc11_original_path
mov eax,3DCCCCCD
movd xmm0,eax
minss xmm1,xmm0
movss xmm0,[nc11_data+48]
subss xmm0,xmm1
movss [nc11_data+48],xmm0
xorps xmm2,xmm2
ucomiss xmm0,xmm2
jbe nc11_original_path
cmp byte ptr [r10+EC0],0
jne nc11_original_path
cvtss2sd xmm1,xmm1
cvtss2sd xmm2,[nc11_data+4C]
mulsd xmm1,xmm2
movupd xmm3,[r10+2F0]
movsd xmm4,[r10+300]
movupd [r10+308],xmm3
movsd [r10+318],xmm4
xorpd xmm0,xmm0
movupd [r10+2F0],xmm0
movsd [r10+300],xmm0
movupd [r11+D8],xmm0
movsd [r11+E8],xmm0
cmp dword ptr [nc11_data+54],0
je nc11_done
movapd xmm0,xmm3
unpckhpd xmm0,xmm0
cvtss2sd xmm4,[nc11_data+50]
movapd xmm2,xmm3
mulsd xmm2,xmm2
movapd xmm5,xmm0
mulsd xmm5,xmm5
addsd xmm2,xmm5
movapd xmm5,xmm4
mulsd xmm5,xmm5
addsd xmm2,xmm5
ucomisd xmm2,xmm2
jp nc11_done
mov rax,426D1A94A2000000
movq xmm5,rax
ucomisd xmm2,xmm5
ja nc11_done
mov rax,3FF0000000000000
movq xmm5,rax
ucomisd xmm2,xmm5
jbe nc11_vector
sqrtsd xmm2,xmm2
divsd xmm3,xmm2
divsd xmm0,xmm2
divsd xmm4,xmm2
nc11_vector:
mulsd xmm3,xmm1
mulsd xmm0,xmm1
mulsd xmm4,xmm1
movsd [rsp+40],xmm3
movsd [rsp+48],xmm0
movsd [rsp+50],xmm4
mov rcx,rdx
lea rdx,[rsp+40]
xor r8d,r8d
xor r9d,r9d
mov byte ptr [rsp+20],1
call qword ptr [nc11_offset]
inc qword ptr [nc11_data+58]
nc11_done:
movdqu xmm1,[rsp+70]
add rsp,88
pop r11
pop r10
pop r9
pop r8
pop rdx
pop rcx
pop rax
popfq
ret
nc11_original_path:
movdqu xmm1,[rsp+70]
add rsp,88
pop r11
pop r10
pop r9
pop r8
pop rdx
pop rcx
pop rax
popfq
jmp qword ptr [nc11_original]

align 10 CC
nc11_original:
dq %X
nc11_offset:
dq %X
nc11_data:
resb 80
]==]):format(b+B.tick,b+B.tick,b+B.offset)
 local ok,why=autoAssemble(txt);assert(ok,tostring(why or 'Сборка режима полёта не удалась'))
 local code=getAddressSafe('tlc11_nc_page');local data=getAddressSafe('nc11_data')
 assert(code and data and data&gt;code and data&lt;code+0x2000 and readQword(data)==0,'Состояние режима недоступно')
 return {pid=getOpenedProcessID(),base=b,code=code,data=data}
end
local function checkActiveSlot(st) return readQword(st.base+B.slot)==st.code end
local function endNC()
 local st=P.active.noclip;if not st then return end
 if getOpenedProcessID()~=st.pid or getAddressSafe('VoyageSteam-Win64-Shipping.exe')~=st.base then P.active.noclip=nil;return end
 paused(function()
  -- An already-dispatched tick may return here even after the slot has been restored.
  -- Disable the current target first and retain both native code and its data for the process lifetime.
  assert(writeQword(st.data,0));assert(writeFloat(st.data+0x48,0))
  if checkActiveSlot(st) then exchange(st.base+B.slot,st.code,st.base+B.tick)
  else assert(readQword(st.base+B.slot)==st.base+B.tick,'Другой мод изменил слот. Его значение оставлено без изменений') end
 end)
 P.active.noclip=nil
end
local function lease(st,speed)
 speed=tonumber(speed) or 600;assert(speed==speed and speed&gt;=1 and speed&lt;=10000,'Скорость полёта должна быть от 1 до 10000 см/с')
 assert(getOpenedProcessID()==st.pid and TLC.U.base==st.base and checkActiveSlot(st),'Изменился адрес игры или слот перемещения')
 assert(still(st.w) and TLC.world()==st.w.o and still(st.p) and TLC.controlledPawn(false)==st.p.o and still(st.m) and still(st.r) and readQword(st.p.o+0x1b8)==st.r.o and readQword(st.p.o+0x330)==st.m.o and readQword(st.m.o+0xa8)==st.p.o,'Персонаж или мир сменился. Включите режим заново')
 local focus=getForegroundProcess()==st.pid
 assert(writeFloat(st.data+0x4c,speed));assert(writeFloat(st.data+0x50,focus and ((isKeyPressed(0x20) and 1 or 0)-(isKeyPressed(0x11) and 1 or 0)) or 0))
 local scale=TLC.active.gametime and TLC.settings.gametime or 1
 assert(writeInteger(st.data+0x54,focus and 1 or 0));assert(writeFloat(st.data+0x48,0.6*math.max(1,math.min(scale,10))))
end
local function startNC(speed)
 if P.active.noclip then return end
 local b=TLC.U.base;assert(b and getAddressSafe('VoyageSteam-Win64-Shipping.exe')==b,'Сначала подключитесь к игре')
 local pe=readInteger(b+0x3c);assert(pe and readInteger(b+pe+8)==0x6EA3F16C and readInteger(b+pe+0x50)==0xCDAB000,'Иная сборка игры')
 checkBytes(b+B.tick,tickBytes);checkBytes(b+B.offset,addBytes);checkBytes(b+B.ladder,ladderBytes)
 local p=TLC.player(true);assert(p==TLC.controlledPawn(false),'Для прохождения сквозь стены выйдите из транспорта')
 assert(readBytes(p+0xec0,1)==0,'Сойдите с лестницы перед включением')
 local m=readQword(link(p,'CharacterMovement',8,0x330));local r=readQword(link(p,'RootComponent',8,0x1b8))
 assert(TLC.U.isA(m,'VoyageCharacterMovementComponent') and TLC.U.isA(r,'CapsuleComponent') and readQword(m)==b+B.vtable,'Другой класс движения')
 assert(readQword(link(m,'PawnOwner',8,0x188))==p and readQword(m+0xa8)==p and readQword(link(m,'UpdatedComponent',8,0xc0))==r,'Не совпадают владелец и капсула перемещения')
 link(p,'ControlInputVector',24,0x2f0);link(p,'LastControlInputVector',24,0x308);link(m,'Velocity',24,0xd8)
 local cache=rawget(_G,'TLCNoclip655540')
 if cache and (cache.pid~=getOpenedProcessID() or cache.base~=b or getAddressSafe('tlc11_nc_page')~=cache.code or getAddressSafe('nc11_data')~=cache.data) then cache=nil end
 assert(readQword(b+B.slot)==b+B.tick,'Другой мод уже меняет обработчик движения')
 if not cache then
  -- Clear any obsolete CE names after an earlier target process exited.
  for _,n in ipairs({'tlc11_nc_page','nc11_data'})do pcall(unregisterSymbol,n) end
  cache=build(b);_G.TLCNoclip655540=cache
 end
 local st={pid=cache.pid,base=b,data=cache.data,code=cache.code,p=ident(p),m=ident(m),r=ident(r),w=ident(TLC.world())}
 P.active.noclip=st
 local ok,e=pcall(function()
  paused(function()
   assert(still(st.p) and still(st.m) and still(st.r) and TLC.controlledPawn(false)==p,'Игровой мир уже изменился')
   assert(writeQword(st.data,0));assert(writeQword(st.data+8,m));assert(writeQword(st.data+16,r))
   for _,v in ipairs({{0x18,st.p},{0x28,st.m},{0x38,st.r}}) do assert(writeQword(st.data+v[1],v[2].e));assert(writeInteger(st.data+v[1]+8,v[2].s)) end
   exchange(b+B.slot,b+B.tick,st.code);lease(st,speed);assert(writeQword(st.data,p))
  end)
 end)
 if not ok then pcall(endNC);error(e,0) end
end
local oldStart,oldTick,oldStop=P.start,P.tick,P.stop
function P.start(k,m) if k=='noclip' then return startNC(m)end;return oldStart(k,m)end
function P.tick(k,m)
 if k~='noclip' then return oldTick(k,m)end
 local st=P.active.noclip;if st then local ok,e=pcall(lease,st,m);if not ok then pcall(endNC);error(e,0)end end
end
function P.stop(k) if k=='noclip' then return endNC()end;return oldStop(k)end
end
-- 0.11.0.655540: reflected properties of the current boat hull. Uses no native calls.
do
local M={};TLC.Misc11=M
local function obj(a)return type(a)=='number' and a&gt;=0x10000 and a%8==0 end
local function requireField(o,n,ty)
 local a,sz,f,t=TLC.refOffset(o,n);assert(a and t==ty,'Поле корпуса не подтверждено: '..n);return a,sz,f
end
local function sub(st,n,ty)
 local f=readQword(st+0x50);local seen={}
 for i=1,256 do
  if not obj(f) or seen[f] then break end;seen[f]=true
  if TLC.U.name(readInteger(f+0x20))==n then
   local c=readQword(f+8);local t=obj(c) and TLC.U.name(readInteger(c+8))
   assert(t==ty,'Изменился тип параметра: '..n)
   return readInteger(f+0x44),readInteger(f+0x34)
  end
  f=readQword(f+0x18)
 end
 error('Поле структуры не найдено: '..n,0)
end
local function shipFromOuter(o)
 local seen={}
 for i=1,12 do
  if not TLC.valid(o) or seen[o] then return end;seen[o]=true
  if TLC.U.isA(o,'VoyageBoatPawn') then return o end;o=readQword(o+0x20)
 end
end
local function boat()
 local p=TLC.controlledPawn(true);if TLC.U.isA(p,'VoyageBoatPawn') then return p end
 -- If standing on a component owned by the boat, it is also unambiguous.
 if TLC.U.isA(p,'VoyageCharacter') then
  local off,sz,f,ty=TLC.refOffset(p,'BasedMovement')
  if off and ty=='StructProperty' then
   local st=readQword(f+0x70)
   if TLC.valid(st) and TLC.U.n(st)=='BasedMovementInfo' then
    local bo,bs=sub(st,'MovementBase','ObjectProperty')
    if bo and bs==8 and bo+bs&lt;=sz then local b=shipFromOuter(readQword(p+off+bo));if b then return b end end
   end
  end
 end
 error('Сядьте за штурвал нужного судна и повторите.',0)
end
local function inspect(b)
 assert(TLC.U.isA(b,'VoyageBoatPawn'),'Судно недоступно.')
 local o=readQword(b+requireField(b,'DestructibleObjectComponent','ObjectProperty'))
 assert(TLC.U.isA(o,'VoyageDestructibleObjectComponent') and readQword(o+0x20)==b,'Компонент корпуса недоступен.')
 local hull,hz=requireField(o,'Health','FloatProperty');local off,sz,f=requireField(o,'DestructibleObjectProperties','StructProperty')
 local st=readQword(f+0x70)
 assert(hz==4 and TLC.valid(st) and TLC.U.n(st)=='VoyageDestructibleObjectProperties' and TLC.U.c(st)=='ScriptStruct','Не подтверждён формат прочности корпуса.')
 local a={};for _,n in ipairs({'Health','DirectDamageMultiplier','CollisionDamageMultiplier'}) do
  local j,w=sub(st,n,'FloatProperty');assert(j and j&gt;=0 and w==4 and j+w&lt;=sz,'Не подтверждён параметр корпуса: '..n);a[n]=o+off+j
 end
 local health,maximum=readFloat(o+hull),readFloat(a.Health)
 assert(health and health&gt;0 and maximum and maximum&gt;=health and maximum&lt;1e10,'Судно разрушено или значение прочности недоступно.')
 return {boat=b,component=o,health=health,maximum=maximum,hp=o+hull,direct=a.DirectDamageMultiplier,collision=a.CollisionDamageMultiplier}
end
function M.info() return inspect(boat()) end
local function still(st)
 if getOpenedProcessID()~=st.pid or TLC.U.base~=st.base or TLC.world()~=st.world then return false end
 for _,o in ipairs({st.boat,st.component}) do
  local valid,entry=TLC.valid(o);local ref=st[o]
  if not valid or not ref or entry~=ref.entry or readInteger(entry+0x10)~=ref.serial or readQword(o+0x10)~=ref.class or readInteger(o+0x18)~=ref.name or readInteger(o+0x1c)~=ref.number then return false end
 end
 return readQword(st.component+0x20)==st.boat
end
local function writeF(a,v)
 assert(writeFloat(a,v) and readFloat(a)==v,'Не удалось подтвердить изменение параметра корпуса.')
end
function M.guard(on)
 if not on then
  local s=M.active;if not s then return true end
  if still(s) then
   for _,w in ipairs(s.values) do
    local now=readFloat(w.a);assert(now,'Прочность временно недоступна. Повтори отключение.')
    if now==0 and w.v~=0 then writeF(w.a,w.v) end
   end
  end
  M.active=nil;return true
 end
 if M.active then M.guard(false) end
 local s=M.info();s.pid=getOpenedProcessID();s.world=TLC.world();s.base=TLC.U.base
 for _,o in ipairs({s.boat,s.component}) do local valid,entry=TLC.valid(o);assert(valid and entry,'Состояние судна изменилось.');s[o]={entry=entry,serial=readInteger(entry+0x10),class=readQword(o+0x10),name=readInteger(o+0x18),number=readInteger(o+0x1c)} end
 s.values={};for _,a in ipairs({s.direct,s.collision}) do local v=readFloat(a);assert(v and v&gt;=0 and v&lt;=100000,'Значение множителя повреждений недоступно.');s.values[#s.values+1]={a=a,v=v} end
 assert(still(s),'Состояние судна изменилось.');M.active=s
 local ok,err=pcall(function()for _,w in ipairs(s.values) do if w.v~=0 then writeF(w.a,0) end end end)
 if not ok then pcall(M.guard,false);error(err,0) end;return true
end
function M.tick()
 local st=M.active
 assert(st and still(st),'Прежнее судно недоступно. Защита корпуса выключена.')
 local p=TLC.controlledPawn(false)
 if p and TLC.U.isA(p,'VoyageBoatPawn') then assert(p==st.boat,'Судно сменилось. Включи защиту на нужном судне.') end
 for _,w in ipairs(st.values) do assert(readFloat(w.a)==0,'Параметры корпуса изменились. Проверь судно.') end
end
function M.repair(expected)
 local s=M.info()
 if expected then assert(expected.boat==s.boat and expected.component==s.component and expected.hp==s.hp and expected.maximum==s.maximum,'Цель ремонта изменилась.') end
 if s.health~=s.maximum then writeF(s.hp,s.maximum) end
 return s.health,s.maximum
end
function M.forget()M.active=nil end
end

-- Boat propulsion: change the target linear speed per unit of rotor RPM.
do
local B={};TLC.Bonus11=B
local prop='RotationSpeedToLinearSpeed'
local function field(o,n,t,sz)
 local a,w,f,ty=TLC.refOffset(o,n);assert(a and ty==t and sz==w,'Изменилось поле судна: '..n);return a,f
end
local function part(o,n,t)
 local a=field(o,n,'ObjectProperty',8);local p=readQword(o+a)
 return TLC.valid(p) and (not t or TLC.U.isA(p,t)) and p or nil
end
local function samebytes(a,pattern)
 local ce=readBytes(a,#pattern,true);if not ce or #ce~=#pattern then return false end
 for i,t in ipairs(pattern) do if ce[i]~=t then return false end end;return true
end
local function rows()
 local boat=TLC.controlledPawn(true);assert(TLC.U.isA(boat,'VoyageBoatPawn'),'Сядьте за штурвал судна с установленным винтом.')
 local root=part(boat,'RootComponent','SceneComponent');local level=part(boat,'LevelInstanceComponent','VoyageLevelInstanceComponent')
 assert(root and level,'Недоступны компоненты судна.')
 local off,f=field(level,'OwnedActors','ArrayProperty',16);local inner=readQword(f+0x78);local ft=inner and readQword(inner+8)
 assert(ft and TLC.U.name(readInteger(ft+8))=='WeakObjectProperty' and readInteger(inner+0x34)==8,'Не подтверждён список оборудования судна.')
 local ar=readQword(level+off);local n=readInteger(level+off+8);local cap=readInteger(level+off+12);assert(n and cap and n&gt;=0 and n&lt;=cap and cap&lt;=16384 and (n==0 or ar and ar&gt;0x10000),'Недоступен список оборудования судна.')
 local physics=0x5C48B50
 assert(samebytes(TLC.U.base+physics+0x15e,{0xF3,0x0F,0x10,0x7B,0x0C,0x0F,0x5A,0xFF,0xF2,0x0F,0x58,0xD0,0xF3,0x0F,0x10,0x43,0x10,0xF2,0x0F,0x59,0x7B,0x20}),'Не подтверждена формула тяги в текущей сборке.')
 local found,unique={},{}
 for i=0,n-1 do
  local index=readInteger(ar+8*i);local serial=readInteger(ar+8*i+4);local o,entry=TLC.U.at(index)
  if entry and serial and serial&gt;0 and readInteger(entry+0x10)==serial and not unique[o] and TLC.U.isA(o,'VoyageModuleRotorActor') then
   local r=part(o,'RootComponent','SceneComponent')
   for k=1,64 do
    if not r then break end
    if r==root then
     local fo=field(o,prop,'FloatProperty',4);local vt=readQword(o+0x308)
     assert(fo==0x314 and vt and readQword(vt+8)==TLC.U.base+physics,'Не подтверждён тип двигателя.')
     local value=readFloat(o+fo);assert(value and value&gt;0 and value&lt;1e6,'Не удалось прочитать коэффициент винта.')
     found[#found+1]={obj=o,addr=o+fo,entry=entry,serial=serial,was=value,class=readQword(o+16),name=readInteger(o+24),number=readInteger(o+28)};unique[o]=true;break
    end
    r=part(r,'AttachParent','SceneComponent')
   end
  end
 end
 assert(#found&gt;0 and #found&lt;=64,'На управляемом судне не найден совместимый гребной винт.');return found,boat
end
local function put(a,v)
 assert(writeFloat(a,v) and readFloat(a)==v,'Не удалось изменить коэффициент винта.')
end
local function sameRotor(w)
 local ok,entry=TLC.valid(w.obj)
 return ok and entry==w.entry and readInteger(entry+16)==w.serial and readQword(w.obj+16)==w.class and readInteger(w.obj+24)==w.name and readInteger(w.obj+28)==w.number
end
function B.tick()
 local st=B.active
 assert(st and TLC.world()==st.world and TLC.controlledPawn(false)==st.boat,'Ты вышел из-за штурвала или сменил лодку. Множитель тяги выключен.')
 for _,w in ipairs(st.rows) do
  assert(sameRotor(w) and readFloat(w.addr)==w.set,'Прежний винт или его параметры изменились. Проверь оборудование лодки.')
 end
end
function B.speed(on,mult)
 local s=B.active
 if s then
  if getOpenedProcessID()==s.pid and TLC.U.base==s.base and TLC.world()==s.world then
   for _,w in ipairs(s.rows) do
    if w.set and sameRotor(w) then
     local now=readFloat(w.addr);assert(now,'Тяга винта недоступна. Повтори отключение.')
     if now==w.set and now~=w.was then put(w.addr,w.was) end
    end
   end
  end
  B.active=nil
 end
 if not on then return true end
 mult=tonumber(mult) or 2;assert(mult==mult and mult&gt;0 and mult&lt;=20,'Множитель скорости должен быть больше 0 и не выше 20.')
 local list,boat=rows();s={pid=getOpenedProcessID(),base=TLC.U.base,world=TLC.world(),rows=list,boat=boat};B.active=s
 local ok,err=pcall(function()
  for _,w in ipairs(list) do w.set=string.unpack('f',string.pack('f',w.was*mult));assert(readFloat(w.addr)==w.was,'Состояние винта изменилось.');put(w.addr,w.set) end
 end)
 if not ok then pcall(B.speed,false);error(err,0) end;return #list
end
function B.forget() B.active=nil end
end


TLC.ids['invincible']=101;TLC.routes['invincible']='craft'
TLC.ids['health']=102;TLC.routes['health']='player'
TLC.ids['battery']=103;TLC.routes['battery']='player'
TLC.ids['weight']=107;TLC.routes['weight']='player'
TLC.ids['cold']=112;TLC.routes['cold']='craft'
TLC.ids['ammo']=106;TLC.routes['ammo']='extra'
TLC.ids['seedCountdown']=115;TLC.routes['seedCountdown']='extra'
TLC.ids['speed']=202;TLC.routes['speed']='player'
TLC.ids['float']=104;TLC.routes['float']='player'
TLC.ids['noclip']=118;TLC.routes['noclip']='player'
TLC.ids['boatSpeed']=209;TLC.routes['boatSpeed']='bonus'
TLC.ids['boatProtect']=111;TLC.routes['boatProtect']='misc'
TLC.ids['noresources']=113;TLC.routes['noresources']='craft'
TLC.ids['materials']=401;TLC.routes['materials']='craft'
TLC.ids['fast']=402;TLC.routes['fast']='craft'
TLC.ids['instantBuild']=802;TLC.routes['instantBuild']='craft'
TLC.ids['tools']=803;TLC.routes['tools']='craft'
TLC.ids['craftPower']=403;TLC.routes['craftPower']='craft'
TLC.ids['noon']=501;TLC.routes['noon']='world'
TLC.ids['time']=504;TLC.routes['time']='world'
TLC.ids['gametime']=506;TLC.routes['gametime']='world'
TLC.ids['weather']=503;TLC.routes['weather']='world'
TLC.ids['wind']=510;TLC.routes['wind']='world'
TLC.ids['clearWater']=513;TLC.routes['clearWater']='extra'
-- ID 803, revision 2. Let the maintenance ability compute its own progress, charge
-- and completion from a single hold clock. No edits to duration getters or item data.
do
local T={};TLC.Tools803=T
local U=TLC.U
local kinds={
 BP_Equipment_DismantleTool_C='BP_ToolAbility_Maintenance_Dismantle_C',
 BP_Equipment_RepairTool_C='BP_ToolAbility_Maintenance_Repair_C'
}
local function exact(base,rva,s)
 local v=readBytes(base+rva,#s//2,true)
 if not v or #v~=#s//2 then return false end
 for i=1,#v do if v[i]~=tonumber(s:sub(2*i-1,2*i),16) then return false end end
 return true
end
local clocks={
 {0x5BD791C,'4180BE8506000000741FF3410F108690060000F3410F11868C060000F30F58C6F3410F118690060000'},
 {0x5BD732C,'F30F5E45B4440F28C8F3410F59868C060000F3450F598E90060000'},
 {0x5BD73DA,'F3410F10B690060000488B9898050000'},
 {0x5BCA7A5,'F30F1199D4000000'}
}
local stock={{0x5DE4801,'F30F10B300030000'},{0x5DE480B,'F30F10B3A4020000'},{0x5DE0A6D,'F30F108200030000'},{0x5DE0A76,'F30F1082A4020000'},{0x5E2308C,'F30F1083A4020000'}}
function T.check()
 TLC.need();local b=TLC.base
 for _,v in ipairs(stock) do assert(exact(b,v[1],v[2]),'Старая правка длительности активна. Сними галочку в прежней таблице или перезапусти игру.') end
 for _,v in ipairs(clocks) do assert(exact(b,v[1],v[2]),'Не подтверждён игровой таймер инструмента для сборки 0.11.0.655540.') end
 return true
end
local function field(o,n,expect,width,ty)
 local off,sz,desc,k=TLC.refOffset(o,n)
 if off~=expect or sz~=width or k~=ty then return end
 return o+off,desc
end
local function each(o,n,at,cb)
 local m,f=field(o,n,at,80,'MapProperty')
 if not m or readInteger(f+0x80)~=8 or readInteger(f+0x8c)~=24 then return end
 local count,cap=readInteger(m+8),readInteger(m+12);local data=readQword(m)
 if not data or data&lt;65536 or not count or count&lt;1 or count&gt;64 or not cap or cap&lt;count or readInteger(m+40)~=count then return end
 local bits=readQword(m+32); if bits==0 then bits=m+16 end
 if not bits or bits&lt;65536 then return end
 for i=0,count-1 do
  local b=readInteger(bits+4*(i//32))
  if b and (b&amp;(1&lt;&lt;(i%32)))~=0 then
   local cell=data+24*i+8;local obj=readQword(cell)
   if TLC.valid(obj) then local s=cb(obj);if s then
    if readQword(m)~=data or readQword(cell)~=obj then return end
    return s
   end end
  end
 end
end
local function key(o)
 local ok,entry=TLC.valid(o);if not ok then return end
 local serial=readInteger(entry+16);if serial then return {o,entry,serial,readQword(o+16)} end
end
local function valid(k)
 if not k then return false end
 local ok,e=TLC.valid(k[1]);return ok and k[2]==e and readInteger(e+16)==k[3] and readQword(k[1]+16)==k[4]
end
local function find()
 local p=TLC.player(false)
 if not p or p~=TLC.controlledPawn(false) then return end
 local ho=field(p,'WeaponHolsterComponent',0x6B0,8,'ObjectProperty');local h=ho and readQword(ho)
 if not h or not U.isA(h,'VoyageWeaponHolsterComponent') then return end
 return each(h,'SlotActors',0xA08,function(o)
  local kind=kinds[U.c(o)]
  if not kind or readBytes(o+0x685,1)~=1 then return end
  local mode=field(o,'ActivationMode',0x7B8,1,'EnumProperty')
  if not mode or readBytes(mode,1)~=8 then return end
  return each(o,'AbilityComponents',0x718,function(a)
   if U.c(a)~=kind or readQword(a+32)~=o then return end
   local charging=field(a,'bCharging',0x230,1,'BoolProperty')
   local target=field(a,'AbilityTarget',0x258,8,'ObjectProperty')
   local charge=field(a,'AbilityCharge',0xd4,4,'FloatProperty')
   if not (charging and target and charge) or readBytes(charging,1)~=1 then return end
   local t=readQword(target);local hold=readFloat(o+0x690);local prev=readFloat(o+0x68C);local amount=readFloat(charge)
   if not (TLC.valid(t) and hold and hold&gt;0 and hold&lt;180 and prev and prev&gt;=0 and prev&lt;=hold and amount and amount&gt;=0 and amount&lt;=1.001) then return end
   return {op=key(o),ab=key(a),dest=key(t),o=o,a=a,who=p,held=hold}
  end)
 end)
end
function T.step()
 if not TLC.active.tools or TLC.busy or not TLC.sameGame() or getForegroundProcess()~=TLC.pid or isPaused() then T.last=nil;return end
 local prev=T.last;local s=find();T.last=s
 if not s or not prev or s.who~=prev.who or s.a~=prev.a or s.o~=prev.o or not s.dest or not prev.dest or s.dest[1]~=prev.dest[1] then return end
 if not (valid(prev.op) and valid(prev.ab) and valid(prev.dest)) then T.last=nil;return end
 local dt=s.held-prev.held
 local scale=TLC.active.gametime and TLC.settings.gametime or 1
 if not (dt&gt;0 and dt&lt;=0.35*math.max(1,math.min(scale,10)) and s.held&gt;=0.075) then return end
 -- Only progress a started hold. No automatic press, target change or fabricated completion.
 local addr=s.o+0x690;local v=math.min(180,math.max(1.05,s.held+math.min(1.5,dt*9)))
 if v&lt;=s.held or readQword(s.a+0x258)~=s.dest[1] or readBytes(s.a+0x230,1)~=1 or readBytes(s.o+0x685,1)~=1 then return end
 if TLC.controlledPawn(false)~=s.who or readFloat(addr)~=s.held then return end
 local expected=string.unpack('f',string.pack('f',v))
 assert(writeFloat(addr,expected),'Игра не приняла новое время удержания инструмента.')
 local after=readFloat(addr)
 if after and after&gt;=expected then s.held=expected;T.steps=T.steps+1;T.missed=0
 elseif after==s.held then
  T.missed=(T.missed or 0)+1;T.last=nil
  assert(T.missed&lt;3,'Игра трижды не подтвердила ускорение. Проверь подключение.')
 else T.last=nil end
end
function T.stop()
 if T.timer then T.timer.Enabled=false;T.timer.destroy();T.timer=nil end
 T.last=nil
end
function T.toggle(on)
 T.stop()
 if not on then return end
 T.check();T.steps=0;T.missed=0
 local timer=createTimer(nil,false);T.timer=timer;timer.Interval=60
 timer.OnTimer=function()
  local ok,err=pcall(T.step)
  if not ok then
   timer.Enabled=false;TLC.log(err)
   local m=getAddressList().getMemoryRecordByID(803);if m and m.Active then m.Active=false else T.stop();TLC.active.tools=nil end
  end
 end
 timer.Enabled=true
end
end
local function record(id) return getAddressList().getMemoryRecordByID(id) end
local function clearRec(id) local r=record(id);if r and r.Active then r.Active=false end end
function TLC.attach()
 if TLC.sameGame() then return end
 assert(not TLC.pid,'Сперва выключи подключение к прежнему процессу.')
 local pid;local n=0
 for k,v in pairs(getProcessList()) do
  if type(k)=='number' and type(v)=='string' and (v:match('([^\\/]+)$') or v):lower()==exe:lower() then n=n+1;pid=k end
 end
 assert(n==1,n==0 and 'Запусти The Last Caretaker и загрузи мир.' or 'Запущено несколько экземпляров игры.')
 if getOpenedProcessID()~=pid then openProcess(pid) end
 assert(getOpenedProcessID()==pid,'Не удалось подключиться к игровому процессу.')
 local b=getAddressSafe(exe); assert(b and b&gt;65536,'Не удалось найти модуль игры.')
 local p=readInteger(b+60)
 assert(readSmallInteger(b)==0x5a4d and p and p&gt;=64 and p&lt;=0x1000 and readInteger(b+p)==0x4550 and (readSmallInteger(b+p+4) or 0)&amp;0xffff==0x8664,'Неизвестный исполняемый файл.')
 assert(readInteger(b+p+8)==0x6ea3f16c and readInteger(b+p+0x50)==0xCDAB000,'Для этого файла игры профиль 0.11.0.655540 не подтверждён.')
 TLC.initUE(b);TLC.pid=pid;TLC.base=b;TLC.identity=readQword(TLC.U.go)
 if not TLC.timer then TLC.timer=createTimer(nil,false);TLC.timer.Interval=200;TLC.timer.OnTimer=function() TLC.pulse() end end
 TLC.timer.Enabled=true;message('Подключено к 0.11.0.655540. Функции пока выключены.')
end
local function resetLocal()
 TLC.Tools803.stop()
 TLC.active={};TLC.P11.active={};TLC.Extra11.forget();TLC11Craft.active={}
 if TLC.W11 then TLC.W11.active={} end
 if TLC.Misc11 and TLC.Misc11.forget then TLC.Misc11.forget() end
 if TLC.Bonus11 then TLC.Bonus11.forget() end
 TLC.resetUE();TLC.pid=nil;TLC.base=nil;TLC.identity=nil
end
local function apply(key,on)
 local r=assert(TLC.routes[key],key)
 if r=='craft' then return TLC11Craft.toggle(key,on)
 elseif r=='extra' then return TLC.Extra11.toggle(key,on)
 elseif r=='player' then if on then return TLC.P11.start(key,TLC.settings[key]) else return TLC.P11.stop(key) end
 elseif r=='world' then if on then return TLC.W11.start(key,TLC.settings[key],TLC.settings.windDir) else return TLC.W11.stop(key) end
 elseif r=='misc' then return TLC.Misc11.guard(on) elseif r=='bonus' then return TLC.Bonus11.speed(on,TLC.settings.boatSpeed) end
end
function TLC.toggle(key,on)
 if on then
  TLC.need()
  if key=='time' or key=='noon' then assert(not TLC.active[key=='time' and 'noon' or 'time'],'Выключи другую фиксацию часов.') end
  if TLC.active[key] then return end
  apply(key,true);TLC.active[key]=true
 elseif TLC.active[key] then
  if not TLC.sameGame() then
   local pl=getProcessList();local nm=pl[TLC.pid];assert(not nm or nm:lower()~=exe:lower(),'Выбери прежний игровой процесс, чтобы вернуть значения.')
  else apply(key,false) end
  TLC.active[key]=nil
 end
end
function TLC.shutdown(reload)
 if TLC.timer then TLC.timer.Enabled=false end
 local errors={};local other=nil
 if TLC.pid and not TLC.sameGame() then
  local pl=getProcessList();local nm=pl[TLC.pid]
  if nm and ((nm:match('([^\\/]+)$') or nm):lower()==exe:lower()) then
   if getOpenedProcessID()~=TLC.pid then other=getOpenedProcessID();openProcess(TLC.pid) end
   assert(TLC.sameGame(),'Сеанс изменился. Возврат старых значений в другой процесс заблокирован.')
  end
 end
 local old={};for k in pairs(TLC.active) do old[#old+1]=k end
 for _,k in ipairs(old) do
  local ok,e=pcall(TLC.toggle,k,false)
  if ok then pcall(clearRec,TLC.ids[k]) else errors[#errors+1]=tostring(e) end
 end
 if TLC.sameGame() then
  local function drain(active,off)
   local ks={};for key in pairs(active or {}) do ks[#ks+1]=key end
   for _,key in ipairs(ks) do local ok,e=pcall(off,key); if not ok then errors[#errors+1]=tostring(e) end end
  end
  drain(TLC11Craft.active,function(k)TLC11Craft.toggle(k,false)end)
  drain(TLC.P11.active,TLC.P11.stop)
  drain(TLC.Extra11.active,function(k)TLC.Extra11.toggle(k,false)end)
  drain(TLC.W11.active,TLC.W11.stop)
  if TLC.Bonus11 and TLC.Bonus11.active then local ok,e=pcall(TLC.Bonus11.speed,false);if not ok then errors[#errors+1]=tostring(e) end end
  if TLC.Misc11 and TLC.Misc11.active then local ok,e=pcall(TLC.Misc11.guard,false);if not ok then errors[#errors+1]=tostring(e) end end
 end
 if #errors&gt;0 then
  if TLC.timer then TLC.timer.Enabled=true end
  error('Не удалось восстановить все переключатели. '..table.concat(errors,' / '),0)
 end
 resetLocal()
 if other and other&gt;0 and getProcessList()[other] then pcall(openProcess,other) end
 if reload and TLC.timer then TLC.timer.destroy();TLC.timer=nil end
 return true
end
function TLC.pulse()
 if TLC.busy then return end
 if not TLC.sameGame() then
  local ok,e=pcall(TLC.shutdown,false); if ok then pcall(clearRec,1) else message(e) end
  return
 end
 local ticks={};for k in pairs(TLC.active) do if k=='invincible' or TLC.routes[k]=='player' or TLC.routes[k]=='world' or TLC.routes[k]=='misc' or TLC.routes[k]=='bonus' then ticks[#ticks+1]=k end end
 for _,k in ipairs(ticks) do
  local r=TLC.routes[k];local tick=k=='invincible' and TLC11Craft.watch or r=='player' and TLC.P11.tick or r=='world' and TLC.W11.tick or r=='misc' and TLC.Misc11.tick or r=='bonus' and TLC.Bonus11.tick
  if tick then
   local ok,e=pcall(tick,k,TLC.settings[k],TLC.settings.windDir);if not ok then message(e);local stopped,why=pcall(TLC.toggle,k,false);if stopped then pcall(clearRec,TLC.ids[k]) else message(why) end end
  end
 end
end
function TLC.action(which)
 TLC.need()
 if which=='inventory' then
  local rows=TLC.inventory11.rows();local names={};for i,r in ipairs(rows) do names[i]=r.text end
  assert(#rows&gt;0,'В доступных инвентарях нет предметов. Выйди из транспорта и попробуй снова.')
  local i=TLC.pick('Изменить существующий предмет',names);if not i then return end
  local r=rows[i];assert(r.editable,'Описание предмета пока недоступно. Запись отменена.');local n=TLC.number('Количество предметов',r.text..' · Новое количество (1–'..r.limit..')',r.qty,1,r.limit,true)
  if n then TLC.need();TLC.inventory11.change(r,n) end
 elseif which=='playerEditor' then
  local p=TLC.player(true);local rows=TLC.P11.rows();local names={}
  for i,r in ipairs(rows) do names[i]=r.label..'    '..('%.4g'):format(r.value) end
  local i=TLC.pick('Редактор персонажа',names);if not i then return end
  local r=rows[i];local n=TLC.number(r.label,'Новое значение ('..r.min..'–'..r.max..')',r.value,r.min,r.max)
  if n then TLC.need();assert(TLC.player(true)==p,'Персонаж сменился.');TLC.P11.set(r.key,n) end
 elseif which=='boatRepair' then
  local a=TLC.Misc11.info();local ok=messageDialog(('Прочность корпуса: %g из %g. Восстановить до максимума?'):format(a.health,a.maximum),mtConfirmation,mbYes,mbNo)
  if ok==mrYes then TLC.need();local now=TLC.Misc11.info();assert(now.boat==a.boat and now.component==a.component and now.maximum==a.maximum,'Судно или компонент корпуса сменились.');TLC.Misc11.repair(now) end
 elseif which=='preset' then
  local ru={Calm='Штиль',Cheat_Default='Тестовый',Cloudy_Rain='Пасмурно, дождь',Default='Обычная',Fog='Туман',HeavySnow='Сильный снег',High_Waves='Высокие волны',LightSnow='Слабый снег',LightSnow_LowTemp='Слабый снег, холод',LightSnow_Test='Слабый снег, тест',MediumSnow='Умеренный снег',Mid_Waves='Средние волны',Mid_Waves_cloudy='Средние волны, облачно',Rain='Дождь',Snow_Biome_Default='Снежный биом',Storm='Шторм',Storm_NoLightning='Шторм без молний',Strong_Storm='Сильный шторм',Sunny='Солнечно',cloudy='Облачно'}
  local names={'Текущий климат при включении'};for _,p in ipairs(TLC.W11.presets) do names[#names+1]=(ru[p.name] or p.name)..'  ['..p.name..']' end
  local i=TLC.pick('Климатический пресет · высота волн не меняется',names);if i then
   TLC.need()
   local prev=TLC.W11.selected;TLC.W11.selected=i-1
   local ok,err=pcall(function()
    if not TLC.active.weather then record(503).Active=true
    else TLC.W11.active.weather.next=nil;TLC.W11.tick('weather') end
   end)
   if not ok then
    TLC.W11.selected=prev
    if TLC.active.weather and pcall(TLC.toggle,'weather',false) then pcall(clearRec,503) end
    error(err,0)
   end
  end
 elseif which=='diagnostics' then
  local lines={'Профиль 0.11.0.655540 · r4','PID '..TLC.pid,'Мир: '..(TLC.U.n(TLC.world()) or '—'),'Персонаж: '..(TLC.U.n(TLC.player(false)) or '—')}
  local diagNames={invincible='Защита от урона',cold='Холод',noresources='Ресурсы модулей',instantBuild='Строительство',fast='Таймер крафта',tools='Разбор и ремонт',materials='Материалы',craftPower='Электричество станка'}
  for _,k in ipairs({'invincible','cold','noresources','instantBuild','fast','tools','materials','craftPower'}) do
   local ok,why,details=pcall(TLC11Craft.check,k)
   lines[#lines+1]=TLC.ids[k]..' · '..diagNames[k]..' — '..(ok and (details or (TLC.active[k] and 'включено' or 'готово')) or 'не подтверждено · '..tostring(why))
  end
  lines[#lines+1]='Разбор и ремонт · корректировки времени за это включение: '..tostring(TLC.Tools803.steps or 0)
  lines[#lines+1]='Проверяются адреса и состояние переключателей. Результат действия проверь в игре.'
  showMessage(table.concat(lines,'\n'))
 elseif which=='compact' then
  local f=getMainForm();local mode=f.Panel4.Visible
  f.Panel4.Visible=not mode;f.Panel5.Visible=not mode;f.Splitter1.Visible=not mode
 elseif which=='speedValue' or which=='floatValue' or which=='timeValue' or which=='scaleValue' or which=='windValue' or which=='dirValue' or which=='noclipValue' or which=='boatValue' then
  local defs={boatValue={'boatSpeed','Множитель тяги винта',0.05,20},noclipValue={'noclip','Скорость полёта, см/с',1,5000},speedValue={'speed','Скорость передвижения',0.05,20},floatValue={'float','Скорость подъёма, см/с',1,5000},timeValue={'time','Часы суток',0,24},scaleValue={'gametime','Скорость игрового времени',0.05,10},windValue={'wind','Скорость ветра, км/ч',0,300},dirValue={'windDir','Направление ветра, градусы',0,360}}
  local d=defs[which];local n=TLC.number(d[2],'Новое значение ('..d[3]..'–'..d[4]..')',TLC.settings[d[1]],d[3],d[4])
  if n then
   TLC.need()
   if d[1]=='boatSpeed' and TLC.active.boatSpeed then
    local ok,err=pcall(function() TLC.Bonus11.tick();TLC.Bonus11.speed(true,n) end)
    if not ok then
     local stopped=pcall(TLC.toggle,'boatSpeed',false)
     if stopped then pcall(clearRec,TLC.ids.boatSpeed) end
     error(err,0)
    end
   end
   TLC.settings[d[1]]=n
  end
 else error('Неизвестное действие: '..which,0) end
end
function TLC.once(mr,key)
 local function clear()
  local t=createTimer(nil,false);t.Interval=30;t.OnTimer=function() t.destroy();pcall(function() if mr.Active then mr.Active=false end end) end;t.Enabled=true
 end
 if TLC.busy then clear();return end
 TLC.busy=true;local ok,e=pcall(TLC.action,key);TLC.busy=false;clear()
 if not ok then error(e,0) end
end
-- CE invokes this before a different table replaces the current file.
local earlierLoad=rawget(_G,'onTableLoad')
local function handleTableLoad(before,...)
 if before and rawget(_G,'TLC11')==TLC then
  TLC.shutdown(true)
  _G.onTableLoad=earlierLoad
 end
 if earlierLoad then return earlierLoad(before,...) end
end
_G.onTableLoad=handleTableLoad
</LuaScript>
</CheatTable>
