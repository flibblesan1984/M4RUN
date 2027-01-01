# M4RUN v1.1.1

M4RUN now selects the M4 ROM from RAM before triggering commands that return replies. This addresses missing or repeated cartridge entries and launch failures observed with M4 firmware 3.0.4. The save format and BASIC commands are unchanged.

### Hardware verification

M4RUN v1.1.1 passed deployment tests on the same Amstrad Plus and original Duke M4 board with Duke's firmware 2.0.8 and Juergen Leber's firmware 3.0.4. On both versions, M4 Deploy's standard UPDATE.BAS launched Midnight Run GX automatically and the game restored the existing high score.

On 3.0.4, the released ROM replaced an existing CPR. After the board returned to 2.0.8, the tester deleted the CPR before deploying again, confirming that a fresh upload also found the existing save.

### Save compatibility and installation

M4SAVE v2 supports records anywhere in a 16 KiB save file. Existing M4SAVE v1 games and saves need no changes. Games must implement M4 support to save through either launcher.

Back up saves and replace the existing launcher in its slot with M4RUN.ROM. Keep the M4 ROM enabled. Reset to a fresh BASIC prompt. Use only one copy of each launcher.

On a physical Amstrad Plus, the v2 test builds exchanged two full 16 KiB patterns across power cycles. A dual-save game loaded an M4 save on PicoGX, saved a settings change there and restored it on M4 without conversion. The stable ROMs also passed the v1 counter and v2 full-file tests in CPCSyntaxError.

Related downloads include [M4-Navigator](https://github.com/flibblesan1984/M4-Navigator/releases/tag/v1.3.0) and [M4-Save-SDK](https://github.com/flibblesan1984/M4-Save-SDK/releases/tag/v2.0.0).
