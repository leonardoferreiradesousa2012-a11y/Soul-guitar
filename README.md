; AutoHotkey | skull_guitar_boost.ahk | Blox Fruits, Roblox para Windows | runtime: AutoHotkey v2.0+
#Requires AutoHotkey v2.0
#SingleInstance Force

; ---- configuração ----
Game       := "ahk_exe RobloxPlayerBeta.exe"
TriggerKey := "XButton1"        ; botão lateral do rato
Order      := ["Space", "q"]    ; salto, dash. Ordem não confirmada (F7 troca)
Gaps       := [80, 40]          ; ms: M1 até à 1.ª tecla, 1.ª até à 2.ª. Palpite, calibrar
HoldMs     := 30                ; mais de 1 frame a 60 FPS
CooldownMs := 1600              ; cooldown do M1 segundo a wiki, não medido

Enabled := false
LastUse := 0
Held    := Map()

DllCall("winmm\timeBeginPeriod", "UInt", 1)
OnExit(Cleanup)

HotIfWinActive(Game)
Hotkey("*" TriggerKey, Boost)
Hotkey("F6", Toggle)
Hotkey("F7", SwapOrder)
Hotkey("F2", Tune.Bind(1, -10))
Hotkey("F3", Tune.Bind(1, 10))
Hotkey("F4", Tune.Bind(2, -10))
Hotkey("F5", Tune.Bind(2, 10))
HotIfWinActive()
Hotkey("F8", (*) => ExitApp())

Boost(*) {
    global LastUse
    if !CanSend() || A_TickCount - LastUse < CooldownMs
        return
    LastUse := A_TickCount
    if !Tap("LButton")
        return
    SleepMs(Gaps[1])
    if !Tap(Order[1])
        return
    SleepMs(Gaps[2])
    Tap(Order[2])
}

CanSend() => Enabled && WinActive(Game)

SleepMs(ms) => DllCall("Sleep", "UInt", ms)

Tap(key) {
    if !CanSend()
        return false
    Held[key] := true
    Send("{Blind}{" key " down}")
    SleepMs(HoldMs)
    Send("{Blind}{" key " up}")
    Held.Delete(key)
    return true
}

Toggle(*) {
    global Enabled
    Enabled := !Enabled
    if !Enabled
        ReleaseAll()
    SoundBeep(Enabled ? 880 : 440, 80)
    Notify("Boost " (Enabled ? "ligado" : "desligado"))
}

SwapOrder(*) {
    Order.Push(Order.RemoveAt(1))
    ShowTiming()
}

Tune(slot, delta, *) {
    Gaps[slot] := Max(0, Min(500, Gaps[slot] + delta))
    ShowTiming()
}

ShowTiming() => Notify("M1, " Gaps[1] " ms, " Order[1] ", " Gaps[2] " ms, " Order[2])

Notify(text) {
    ToolTip(text)
    SetTimer(ClearTip, -1500)
}

ClearTip() => ToolTip()

ReleaseAll() {
    for key in Held
        Send("{Blind}{" key " up}")
    Held.Clear()
}

Cleanup(*) {
    ReleaseAll()
    DllCall("winmm\timeEndPeriod", "UInt", 1)
}
