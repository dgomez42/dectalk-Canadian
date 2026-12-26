# Canadian DECtalk 4.99

Built from this repository (the classic US English 4.99 of dgomez42/dectalk with `CANADA` on;
see `src/docs/CANADA.md`):

- DECtalk 4.60 R008 voice tables
- the Canadian dictionary (Canadian spellings, places and words, Canadian raising), "zed"
- Canadian text normalization: postal codes, provinces, metric units, ISO dates, highways, C$
- the nine voices as defined in the DECtalk user guide, DECtalk 4.0 intonation and timing
- singing: every note exactly A = 440, smooth glides
- phoneme input as in the DEC versions (no Fonix changes)
- smooth head size: every voice keeps its own loudness from head size 65 to 145, without clipping
- speed split: rates from 20 to 960 words a minute; fast speech keeps its pitch and formants, slow speech
  glides instead of holding still, and slow rates no longer add pauses

Downloads:

- `dectalk-windows.zip`: 32- and 64-bit `dectalk.dll` with `dtalk_us.dic` and the tools
- `dectalk-linux-x86_64.tar.gz`: `say`, `libtts_us.so` and the dictionaries
- `dectalk-macos-arm64.tar.gz`: `say`, the English library and the dictionaries (Apple Silicon)
