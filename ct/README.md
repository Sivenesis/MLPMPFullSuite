# MLPMP Full Suite - Cheat Engine Table (.CT)
**Target Game Client**: *My Little Pony: Magic Princess* (Windows 64-bit / Build `v11.6.0`)  
**Target Executable**: `MyLittlePony_x64.exe`  
**Compatibility**: Cheat Engine 7.4+ (CheatEngineTableVersion 45)

---

## Overview

Updated Cheat Engine table for game client build **v11.6.0** (Windows Store package `11.6.0.0`).
All values using Gameloft's encrypted 20-byte container and 16-byte token ciphers (`rol32`, `ror32`, dual-key XOR, and shadow verification) are seamlessly handled by an embedded Lua synchronization engine.

---

## Verified Offsets Summary (v11.6.0)

### 1. Singletons
- **PlayerManager**: `MyLittlePony_x64.exe + 0x19AC100`
- **LevelManager**: `MyLittlePony_x64.exe + 0x199CD78`
- **StateManager**: `MyLittlePony_x64.exe + 0x199AE38`
- **FortuneShopManager**: `MyLittlePony_x64.exe + 0x19AA538` (Double Pointer)
- **ShopManager / Store Controller**: `MyLittlePony_x64.exe + 0x19AD960`
- **ArenaManager (Event/TLS)**: `MyLittlePony_x64.exe + 0x19B7740`
- **UI Invalidate Cache**: `MyLittlePony_x64.exe + 0x19B19C0`

### 2. Profile Customization Hooks (Section 3)
- **Avatar Gate 1**: `0x5A4030`
- **Avatar Gate 2**: `0x5A430F`
- **Avatar Frame Gate**: `0x5A429F`
- **Background Gate**: `0x5A417F`
- **Background Frame Gate**: `0x5A410F`
- **Cutie Mark Gate**: `0x5A41EF`

### 3. Pony Editor & Costumes Hooks (Section 4)
- **IsPartOwned**: `0x65A450`
- **IsComplete**: `0x937F40`
- **FashionPage Visibility Gates 1-3**: `0x2E2BD3`, `0x2E2C42`, `0x2E2CB1`

### 4. Pets & Fortune Shop (Sections 5-6)
- **IsPetOwned**: `0x5A3A70`
- **Fortune Refresh Used**: `0x4F1629`

### 5. Store Rotation & Purchasing Hooks (Section 7)
- **Rotation Setter**: `0x127BE05`
- **Category Deque Builder**: `0x6A143F`
- **Shelf Render Iterator**: `0x671747`
- **Currency Type Resolver**: `0x6B8A00`
- **Town Store Isolation (Vanilla)**: `0x6B89D0`

---

## How to Use

1. Launch *My Little Pony: Magic Princess*.
2. Open `MLPMPFullSuite_v11.6.0.CT` in Cheat Engine.
3. Attach Cheat Engine to the running `MyLittlePony_x64.exe` process (`File -> Select Process -> MyLittlePony_x64.exe`).
4. Edit any live value directly by double-clicking its **Value** column, or activate toggles/scripts.
