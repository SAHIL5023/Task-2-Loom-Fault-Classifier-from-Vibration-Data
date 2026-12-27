# Cleaning Log

## Code fix (WAV loader)
- Original `load_recording()` hardcoded `FS = 2000` Hz.
- WAV header audit found 185 files at 2000 Hz (4000 frames) and 38 files at 4000 Hz (8000 frames), all mono 16-bit PCM (`4096 counts/g`).
- Updated `load_recording()` to read `w.getframerate()` from each WAV header.
- Original WAV files were never modified; the `note` column is excluded from modelling.

## Exclusions and holds (Rules 1-6, applied in order)
| Rule | recording_id | file | Action / Reason |
| --- | --- | --- | --- |
| Rule 1 (unlisted WAV) | - | wav/lv_0225.wav | Ignored: no row in CSV |
| Rule 2 (missing WAV) | LV-0223 | wav/lv_0223.wav | Dropped: file not found |
| Rule 2 (missing WAV) | LV-0224 | wav/lv_0224.wav | Dropped: file not found |
| Rule 3 (exact copy) | LV-0219 | wav/lv_0219.wav | Dropped: identical bytes to LV-0003 (wav/lv_0003.wav) |
| Rule 3 (exact copy) | LV-0221 | wav/lv_0221.wav | Dropped: identical bytes to LV-0017 (wav/lv_0017.wav) |
| Rule 3 (exact copy) | LV-0220 | wav/lv_0220.wav | Dropped: identical bytes to LV-0126 (wav/lv_0126.wav) |
| Rule 3 (exact copy) | LV-0222 | wav/lv_0222.wav | Dropped: identical bytes to LV-0132 (wav/lv_0132.wav) |
| Rule 3 (exact copy) | LV-0217 | wav/lv_0217.wav | Dropped: identical bytes to LV-0156 (wav/lv_0156.wav) |
| Rule 3 (exact copy) | LV-0218 | wav/lv_0218.wav | Dropped: identical bytes to LV-0163 (wav/lv_0163.wav) |
| Rule 4 (blank label) | LV-0006 | wav/lv_0006.wav | Excluded from training; saved to predict at end |
| Rule 4 (blank label) | LV-0008 | wav/lv_0008.wav | Excluded from training; saved to predict at end |
| Rule 4 (blank label) | LV-0052 | wav/lv_0052.wav | Excluded from training; saved to predict at end |
| Rule 4 (blank label) | LV-0058 | wav/lv_0058.wav | Excluded from training; saved to predict at end |
| Rule 4 (blank label) | LV-0104 | wav/lv_0104.wav | Excluded from training; saved to predict at end |
| Rule 4 (blank label) | LV-0180 | wav/lv_0180.wav | Excluded from training; saved to predict at end |
| Rule 5 (flat signal) | LV-0009 | wav/lv_0009.wav | Dropped: std = 0.000343 g (< 0.01 g) |
| Rule 5 (flat signal) | LV-0141 | wav/lv_0141.wav | Dropped: std = 0.000346 g (< 0.01 g) |
| Rule 5 (flat signal) | LV-0166 | wav/lv_0166.wav | Dropped: std = 0.000346 g (< 0.01 g) |
| Rule 5 (flat signal) | LV-0184 | wav/lv_0184.wav | Dropped: std = 0.000346 g (< 0.01 g) |
| Rule 6 (saturation) | LV-0046 | wav/lv_0046.wav | Dropped: 16 consecutive samples at 16-bit limit (16 total) |
| Rule 6 (saturation) | LV-0076 | wav/lv_0076.wav | Dropped: 18 consecutive samples at 16-bit limit (20 total) |
| Rule 6 (saturation) | LV-0121 | wav/lv_0121.wav | Dropped: 16 consecutive samples at 16-bit limit (16 total) |
| Rule 6 (saturation) | LV-0136 | wav/lv_0136.wav | Dropped: 32 consecutive samples at 16-bit limit (32 total) |
| Rule 6 (saturation) | LV-0176 | wav/lv_0176.wav | Dropped: 16 consecutive samples at 16-bit limit (16 total) |

## Label standardization
- `normal` <- `'normal'`, `'Normal'`, `'NORMAL '`, `'ok - normal'`
- `bearing_wear` <- `'bearing_wear'`, `'bearing wear'`, `'Bearing Wear'`, `'bearing-wear'`, `'BRG WEAR'`
- `belt_slip` <- `'belt_slip'`, `'belt slip'`, `'Belt Slip'`, `'belt slipping'`
- `misalignment` <- `'misalignment'`, `'Misalignment'`, `'mis-alignment'`, `'misaligned'`

## Final counts
- Clean labeled recordings for modelling: **201**
- Unlabeled recordings held for final prediction: **6**
