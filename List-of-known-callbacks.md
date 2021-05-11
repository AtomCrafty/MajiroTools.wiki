Callbacks are registered via `078a756e` (`$event_hook`) or `1295bbda` (`$event_hook_after`) and can be triggered manually with `76ee6c90` (`$do_event`).

|  Callback  | Invoked by                     | Name              |
|------------|--------------------------------|-------------------|
| `7ee67053` | `op.842` subcode `P`           | `PAUSE_IN_HISTORY`|
| `d3ca70e5` | `op.842` subcode `g`           | `GAIZI_OUT`       |
| `04ae36bd` | `op.842` subcode `n`           | `CRLF`            |
| `20ce505d` | `op.842` subcode `p`           | `PAUSE`           |
| `93b38a0b` | `op.842` subcode `w`, `op.841` | `CONSOLE_CLS`     |
| `ec771b85` | `op.842` subcode `x`           | `X_CONTROL`       |
| `1a95282e` | `op.841`                       | `ULTRAFAST_CATCH_NOREAD` |
| `44a4ff72` | `op.841`                       | `NAME_DISP`       |
| `47bb540c` | `op.841`                       | `CONSOLE_WROTE`   |
| `f7a4c8d8` | `op.841`, `sys.a2743878`       | `CONSOLE_ON`      |
| `0d9b7f0e` | `sys.979d1f16`                 | `CONSOLE_OFF`     |
| `42629f01` | scheduled                      | `LOADSAVEMENU_EXIT` |
| `aaf02220` | scheduled                      | `LOADMENU`        |
| `7ce76169` | scheduled                      | `SAVEMENU`        |
| `5399d3af` | scheduled                      | `POPUP_F11`       |
| `57b19bf8` | scheduled                      | `TO_FULL_SCREEN`  |
| `ad050bff` | scheduled                      | `TO_NORMAL_SCREEN`|
| `edf9f4f1` | scheduled                      | `WIDEMODECHANGE`  |
| `4a6bf175` | scheduled                      | `POPUP_EXIT`      |
| `5cf65741` | scheduled                      | `POPUP_F8`        |
| `2bf167d7` | scheduled                      | `POPUP_F9`        |
| `ca908215` | scheduled                      | `POPUP_F12`       |
| `24b05f59` | scheduled                      | `CONFIGMENU`      |
| `38579896` | `WinMain`                      | `HOT_RESET`       |
| `25c4d49f` |                                | `VOICE_END`       |
| `cee99f1a` |                                | `GAIZI_RECOVER`   |
| `34e4ed31` |                                | `RECOVER_FAST`    |