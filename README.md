<?xml version="1.0" encoding="utf-8"?>
<CheatTable CheatEngineTableVersion="45">
  <CheatEntries>
    <CheatEntry>
      <ID>1337142236</ID>
      <Description>"Unlimited Battery"</Description>
      <VariableType>Auto Assembler Script</VariableType>
      <AssemblerScript>[ENABLE]

aobscanmodule(ResourceHook,VoyageSteam-Win64-Shipping.exe,F2xxxxxxxxB0xxC6)
alloc(newmem,$1000,ResourceHook)

label(code)
label(return)

newmem:
movsd xmm2,[NewRes]

code:
  movsd [rax+08],xmm2
  jmp return

NewRes:
dq (double)9999

ResourceHook:
  jmp newmem
return:
registersymbol(ResourceHook)

[DISABLE]

ResourceHook:
  db F2 0F 11 50 08

unregistersymbol(ResourceHook)
dealloc(newmem)

{
// ORIGINAL CODE - INJECTION POINT: VoyageSteam-Win64-Shipping.exe.text+520EB6A

VoyageSteam-Win64-Shipping.exe.text+520EB4E: 66 90                 - nop 2
VoyageSteam-Win64-Shipping.exe.text+520EB50: 48 98                 - cdqe 
VoyageSteam-Win64-Shipping.exe.text+520EB52: 48 8D 0C 40           - lea rcx,[rax+rax*2]
VoyageSteam-Win64-Shipping.exe.text+520EB56: 40 38 3C CA           - cmp [rdx+rcx*8],dil
VoyageSteam-Win64-Shipping.exe.text+520EB5A: 48 8D 04 CA           - lea rax,[rdx+rcx*8]
VoyageSteam-Win64-Shipping.exe.text+520EB5E: 74 0A                 - je VoyageSteam-Win64-Shipping.exe.text+520EB6A
VoyageSteam-Win64-Shipping.exe.text+520EB60: 8B 40 10              - mov eax,[rax+10]
VoyageSteam-Win64-Shipping.exe.text+520EB63: 83 F8 FF              - cmp eax,-01
VoyageSteam-Win64-Shipping.exe.text+520EB66: 75 E8                 - jne VoyageSteam-Win64-Shipping.exe.text+520EB50
VoyageSteam-Win64-Shipping.exe.text+520EB68: 33 C0                 - xor eax,eax
// ---------- INJECTING HERE ----------
VoyageSteam-Win64-Shipping.exe.text+520EB6A: F2 0F 11 50 08        - movsd [rax+08],xmm2
// ---------- DONE INJECTING  ----------
VoyageSteam-Win64-Shipping.exe.text+520EB6F: B0 01                 - mov al,01
VoyageSteam-Win64-Shipping.exe.text+520EB71: C6 86 8D 0D 00 00 01  - mov byte ptr [rsi+00000D8D],01
VoyageSteam-Win64-Shipping.exe.text+520EB78: E9 6B FF FF FF        - jmp VoyageSteam-Win64-Shipping.exe.text+520EAE8
VoyageSteam-Win64-Shipping.exe.text+520EB7D: CC                    - int 3 
VoyageSteam-Win64-Shipping.exe.text+520EB7E: CC                    - int 3 
VoyageSteam-Win64-Shipping.exe.text+520EB7F: CC                    - int 3 
VoyageSteam-Win64-Shipping.exe.text+520EB80: 4C 8B DC              - mov r11,rsp
VoyageSteam-Win64-Shipping.exe.text+520EB83: 55                    - push rbp
VoyageSteam-Win64-Shipping.exe.text+520EB84: 41 56                 - push r14
VoyageSteam-Win64-Shipping.exe.text+520EB86: 49 8D 6B A8           - lea rbp,[r11-58]
}
</AssemblerScript>
    </CheatEntry>
    <CheatEntry>
      <ID>1337142237</ID>
      <Description>"More CHEATS AVAILABLE HERE"</Description>
      <Color>0000FF</Color>
      <VariableType>Auto Assembler Script</VariableType>
      <AssemblerScript>{$LUA}
  if syntaxcheck then return end
  [ENABLE]

--Updated table! (Start)
    --messageDialog('Enable Dark Mode?', mtInformation,mbYes,mbNo)
    if messageDialog("Updated table with more cheats available!\r\n\r\nYou will need Mod Engine to get more cheats and the new updated table\r\n\r\nDownload Mod Engine?", mtConfirmation, mbYes, mbNo) ==mrYes then
       shellExecute("https://modengine.net/threads/3852/")
    else
    end
--Updated table! (End)
  [DISABLE]
</AssemblerScript>
    </CheatEntry>
  </CheatEntries>
  <UserdefinedSymbols/>
  <LuaScript>--Updated table! (Start)
    --messageDialog('Enable Dark Mode?', mtInformation,mbYes,mbNo)
    if messageDialog("Updated table with more cheats available!\r\n\r\nYou will need Mod Engine to get more cheats and the new updated table\r\n\r\nDownload Mod Engine?", mtConfirmation, mbYes, mbNo) ==mrYes then
       shellExecute("https://modengine.net/threads/3852/")
    else
    end
--Updated table! (End)



</LuaScript>
</CheatTable>
