# Orelia-EAC
This is a manual map injector originally made by LeProxy &amp; Stern. The injector was months out of date, and the driver code plus the injector was updated by NG (me)

Why have I decided to do this?
I have decided to do this because I got into an argument with a trusted friend and he said that he WILL leak my fortnite manual-map injector tommorrow. He's somebody known out of the roblox community and he thinks I leaked his LUAU Library fixes when in reality I did not. I gave him access to my discord account and everything and he's still convinced I did it. Thats when he started calling me out everywhere, saying I can't do shit when in reality
I WAS the one who fixed LeProxy's & Stern's Orelia-Injector.\

Credits to:
  Stern & LeProxy for providing the base driver, injector & DLL.
  VMP for the idea of using OBS's game capture hijacking to inject into EAC protected games.
  NG for reversing & recreating everything.
  Synex for inspiring & motivating NG to fix & update the Injector for fortnite & rust.
  ChatGPT & Claude for assisting & making the code.

NOTES:
  I will provide the fixed driver source at a later date, but to fix the driver used with the orelia manual-mapper alongside the injector-client, You have to update these functions: 
  allocate_memory
  attach_process
  free_memory
  zero_memory
  etc.

  According to VMP, you can still get the allocations that EAC uses in their kernel module/driver, they just changed the function signatures, you have to do some digging.
  What I did was use the windows-kernel API functions to do so.

  For the injector-client, You can stay with/hijack discord's internal overlay (DiscordHook64.dll). or use obs's game capture module (graphics-hook64.dll) or another module.
  There's many ways to do it. If you want to use another module/method, look on unknowncheats for more information.

  
