# Datasheet harvest

*2026-12-01. Written by `tools/specs/harvest.py`; recipes in `tools/specs/harvest.yaml`, the manifest in `data/specs/harvest.json` (+ `harvest-edge.json` from madis-pc). Drafts: `data/specs/_drafts/<brand>.yaml` - unreviewed, never read by the site.*

## Sheets per maker

| maker | route | run | listed | datasheets | in cache | new this run | changed | listed, not fetched (robots) | failed | table not read | register models a sheet covers |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Deye | http | 2026-12-01 | 353 | 36 | 37 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| Fox ESS | http | 2026-12-01 | 371 | 66 | 119 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| GoodWe | http | 2026-12-01 | 13 | 13 | 13 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| Growatt | http | 2026-12-01 | 479 | 372 | 0 | 0 | 0 | 372 | 0 | 0 | 0 / 0 |
| Hoymiles | http | 2026-12-01 | 1098 | 150 | 0 | 0 | 0 | 150 | 0 | 0 | 0 / 0 |
| Sofar | http | 2026-12-01 | 47 | 47 | 47 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| Solis | http | 2026-12-01 | - | - | 0 | - | - | - | **route failed**: RuntimeError: navbar API HTTP 500 | - | - |
| Sungrow | http | 2026-12-01 | 57 | 57 | 59 | 0 | 0 | 0 | 0 | 0 | 0 / 0 |
| Kostal | edge | 2026-11-01 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 | 0 / 119 |
| SMA | edge | 2026-11-01 | 47 | 45 | 45 | 45 | 0 | 0 | 0 | 40 | 30 / 184 |
| SolaX | edge | 2026-11-01 | 9 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 / 605 |

"register models a sheet covers": models of that maker in the register snapshot (`web/.data/registers.json`) whose code matches a model column of any harvested sheet - what the drafts could give the site once reviewed. The live `data/specs/` numbers are in the README.

## New sheets (46)

- Kostal: https://www.kostal-solar-electric.com/fileadmin/downloadcenter/kse/DB/KSEM-KEM/DB_KSEM-G2_en.pdf - table not read
- SMA: https://files.sma.de/downloads/CELLULARMODEM-DS-en-19.pdf - table not read
- SMA: https://files.sma.de/downloads/MC-Boxen-DS-en-20.pdf - table not read
- SMA: https://files.sma.de/downloads/Power%20Limiter-DS-en-10.pdf - 5 model columns, 0 register models
- SMA: https://files.sma.de/downloads/RGM-DS-en-19.pdf - table not read
- SMA: https://files.sma.de/downloads/SB30-60-DS-en-61.pdf - 5 model columns, 0 register models
- SMA: https://files.sma.de/downloads/SBS25-1VL-10-DS-en-30.pdf - table not read
- SMA: https://files.sma.de/downloads/SBSE36-60-DS-en-18.pdf - 4 model columns, 0 register models
- SMA: https://files.sma.de/downloads/SBSxx-10-DS-en-31.pdf - table not read
- SMA: https://files.sma.de/downloads/SBxx-1VL-40-DS-en-52.pdf - table not read
- SMA: https://files.sma.de/downloads/SBxx-US-DS-en-41.pdf - table not read
- SMA: https://files.sma.de/downloads/SC2200-2475-DS-en-60.pdf - table not read
- SMA: https://files.sma.de/downloads/SC2xxxUP-2499kW-DS-en-12.pdf - table not read
- SMA: https://files.sma.de/downloads/SC2xxxUP-DS-en-23.pdf - table not read
- SMA: https://files.sma.de/downloads/SC4400UP-JP-DS-en-11.pdf - table not read
- SMA: https://files.sma.de/downloads/SC4xxxUP-DS-en-33.pdf - table not read
- SMA: https://files.sma.de/downloads/SCS-UP-DS-en-24.pdf - table not read
- SMA: https://files.sma.de/downloads/SCS-UP-S-DS-en-22.pdf - table not read
- SMA: https://files.sma.de/downloads/SCS-UP-XT-2S-3S-DS-en-12.pdf - table not read
- SMA: https://files.sma.de/downloads/SCS-UP-XT-2ST-2499kW-DS-en-10.pdf - table not read
- SMA: https://files.sma.de/downloads/SCS-UP-XT-2ST-DS-en-23.pdf - table not read
- SMA: https://files.sma.de/downloads/SCS-UP-XT-DS-en-23.pdf - table not read
- SMA: https://files.sma.de/downloads/SCS3450-UP-XT-JP-DS-en-15.pdf - table not read
- SMA: https://files.sma.de/downloads/SCxxxxUP-2S-3S-DS-en-13.pdf - table not read
- SMA: https://files.sma.de/downloads/SHP-21-DS-en-20.pdf - table not read
- SMA: https://files.sma.de/downloads/SHPS-30-DS-en-07.pdf - 4 model columns, 0 register models
- SMA: https://files.sma.de/downloads/SI44M-80H-13-DS-en-40.pdf - 3 model columns, 0 register models
- SMA: https://files.sma.de/downloads/SI6048US-DS-en-28.pdf - table not read
- SMA: https://files.sma.de/downloads/SIxx-20-DS-en-27.pdf - 2 model columns, 0 register models
- SMA: https://files.sma.de/downloads/SMABackup1P-DS-en-10.pdf - table not read
- SMA: https://files.sma.de/downloads/SMABackup3PKit-DS-en-10.pdf - table not read
- SMA: https://files.sma.de/downloads/SMABackupSTPH-DS-en-11.pdf - 6 model columns, 0 register models
- SMA: https://files.sma.de/downloads/SMASunSpecRSD-DS-en-23.pdf - table not read
- SMA: https://files.sma.de/downloads/SMASunSpecRSD-DS-en_us-32.pdf - table not read
- SMA: https://files.sma.de/downloads/STP110-60-AFCI-DS-en-22.pdf - table not read
- SMA: https://files.sma.de/downloads/STP125-70-DS-en-13.pdf - table not read
- SMA: https://files.sma.de/downloads/STP15-25TL-30-DS-en-41.pdf - table not read
- SMA: https://files.sma.de/downloads/STP3-6-3AV-40-DS-en-41.pdf - 4 model columns, 0 register models
- SMA: https://files.sma.de/downloads/STP50-41-DS-en-20.pdf - table not read
- SMA: https://files.sma.de/downloads/STP8-10-3AV-40-DS-en-41.pdf - 2 model columns, 0 register models
- SMA: https://files.sma.de/downloads/STPHxx-60-DS-en-10.pdf - 6 model columns, 0 register models
- SMA: https://files.sma.de/downloads/STPHxx-70-DS-en-03.pdf - 3 model columns, 0 register models
- SMA: https://files.sma.de/downloads/STPS60-DS-en-31.pdf - table not read
- SMA: https://files.sma.de/downloads/STPxx-3SE-40-DS-en-22.pdf - 4 model columns, 0 register models
- SMA: https://files.sma.de/downloads/STPxx-50-DS-en-24.pdf - table not read
- SMA: https://files.sma.de/downloads/STPxx-80-DS-en-11.pdf - table not read

## Changed sheets (0)

none


## Routes and files that failed (1)

- Solis: route `solis`: RuntimeError: navbar API HTTP 500

## Sheets whose table could not be read (41)

- Kostal: DB_KSEM-G2_en.pdf (https://www.kostal-solar-electric.com/fileadmin/downloadcenter/kse/DB/KSEM-KEM/DB_KSEM-G2_en.pdf) - no model columns found
- SMA: CELLULARMODEM-DS-en-19.pdf (https://files.sma.de/downloads/CELLULARMODEM-DS-en-19.pdf) - no model columns found
- SMA: MC-Boxen-DS-en-20.pdf (https://files.sma.de/downloads/MC-Boxen-DS-en-20.pdf) - no model columns found
- SMA: RGM-DS-en-19.pdf (https://files.sma.de/downloads/RGM-DS-en-19.pdf) - no model columns found
- SMA: SB30-60-DS-en-61.pdf (https://files.sma.de/downloads/SB30-60-DS-en-61.pdf) - title only, no table columns
- SMA: SBS25-1VL-10-DS-en-30.pdf (https://files.sma.de/downloads/SBS25-1VL-10-DS-en-30.pdf) - no model columns found
- SMA: 93b60494_SBSE36-60-DS-en-18.pdf (https://files.sma.de/downloads/SBSE36-60-DS-en-18.pdf) - title only, no table columns
- SMA: SBSxx-10-DS-en-31.pdf (https://files.sma.de/downloads/SBSxx-10-DS-en-31.pdf) - no model columns found
- SMA: SBxx-1VL-40-DS-en-52.pdf (https://files.sma.de/downloads/SBxx-1VL-40-DS-en-52.pdf) - no model columns found
- SMA: SBxx-US-DS-en-41.pdf (https://files.sma.de/downloads/SBxx-US-DS-en-41.pdf) - no model columns found
- SMA: SC2200-2475-DS-en-60.pdf (https://files.sma.de/downloads/SC2200-2475-DS-en-60.pdf) - no model columns found
- SMA: SC2xxxUP-2499kW-DS-en-12.pdf (https://files.sma.de/downloads/SC2xxxUP-2499kW-DS-en-12.pdf) - no model columns found
- SMA: SC2xxxUP-DS-en-23.pdf (https://files.sma.de/downloads/SC2xxxUP-DS-en-23.pdf) - no model columns found
- SMA: SC4400UP-JP-DS-en-11.pdf (https://files.sma.de/downloads/SC4400UP-JP-DS-en-11.pdf) - no model columns found
- SMA: SC4xxxUP-DS-en-33.pdf (https://files.sma.de/downloads/SC4xxxUP-DS-en-33.pdf) - no model columns found
- SMA: SCS-UP-DS-en-24.pdf (https://files.sma.de/downloads/SCS-UP-DS-en-24.pdf) - no model columns found
- SMA: SCS-UP-S-DS-en-22.pdf (https://files.sma.de/downloads/SCS-UP-S-DS-en-22.pdf) - no model columns found
- SMA: SCS-UP-XT-2S-3S-DS-en-12.pdf (https://files.sma.de/downloads/SCS-UP-XT-2S-3S-DS-en-12.pdf) - no model columns found
- SMA: SCS-UP-XT-2ST-2499kW-DS-en-10.pdf (https://files.sma.de/downloads/SCS-UP-XT-2ST-2499kW-DS-en-10.pdf) - no model columns found
- SMA: SCS-UP-XT-2ST-DS-en-23.pdf (https://files.sma.de/downloads/SCS-UP-XT-2ST-DS-en-23.pdf) - no model columns found
- SMA: SCS-UP-XT-DS-en-23.pdf (https://files.sma.de/downloads/SCS-UP-XT-DS-en-23.pdf) - no model columns found
- SMA: SCS3450-UP-XT-JP-DS-en-15.pdf (https://files.sma.de/downloads/SCS3450-UP-XT-JP-DS-en-15.pdf) - no model columns found
- SMA: SCxxxxUP-2S-3S-DS-en-13.pdf (https://files.sma.de/downloads/SCxxxxUP-2S-3S-DS-en-13.pdf) - no model columns found
- SMA: SHP-21-DS-en-20.pdf (https://files.sma.de/downloads/SHP-21-DS-en-20.pdf) - no model columns found
- SMA: SI44M-80H-13-DS-en-40.pdf (https://files.sma.de/downloads/SI44M-80H-13-DS-en-40.pdf) - title only, no table columns
- SMA: SI6048US-DS-en-28.pdf (https://files.sma.de/downloads/SI6048US-DS-en-28.pdf) - no model columns found
- SMA: SMABackup1P-DS-en-10.pdf (https://files.sma.de/downloads/SMABackup1P-DS-en-10.pdf) - no model columns found
- SMA: SMABackup3PKit-DS-en-10.pdf (https://files.sma.de/downloads/SMABackup3PKit-DS-en-10.pdf) - no model columns found
- SMA: SMASunSpecRSD-DS-en-23.pdf (https://files.sma.de/downloads/SMASunSpecRSD-DS-en-23.pdf) - no model columns found
- SMA: SMASunSpecRSD-DS-en_us-32.pdf (https://files.sma.de/downloads/SMASunSpecRSD-DS-en_us-32.pdf) - no model columns found
- SMA: STP110-60-AFCI-DS-en-22.pdf (https://files.sma.de/downloads/STP110-60-AFCI-DS-en-22.pdf) - no model columns found
- SMA: STP125-70-DS-en-13.pdf (https://files.sma.de/downloads/STP125-70-DS-en-13.pdf) - no model columns found
- SMA: STP15-25TL-30-DS-en-41.pdf (https://files.sma.de/downloads/STP15-25TL-30-DS-en-41.pdf) - no model columns found
- SMA: STP3-6-3AV-40-DS-en-41.pdf (https://files.sma.de/downloads/STP3-6-3AV-40-DS-en-41.pdf) - title only, no table columns
- SMA: cfb0c4a6_STP50-41-DS-en-20.pdf (https://files.sma.de/downloads/STP50-41-DS-en-20.pdf) - no model columns found
- SMA: STPHxx-60-DS-en-10.pdf (https://files.sma.de/downloads/STPHxx-60-DS-en-10.pdf) - title only, no table columns
- SMA: STPHxx-70-DS-en-03.pdf (https://files.sma.de/downloads/STPHxx-70-DS-en-03.pdf) - title only, no table columns
- SMA: STPS60-DS-en-31.pdf (https://files.sma.de/downloads/STPS60-DS-en-31.pdf) - no model columns found
- SMA: af0e3e5f_STPxx-3SE-40-DS-en-22.pdf (https://files.sma.de/downloads/STPxx-3SE-40-DS-en-22.pdf) - title only, no table columns
- SMA: c91e26b2_STPxx-50-DS-en-24.pdf (https://files.sma.de/downloads/STPxx-50-DS-en-24.pdf) - no model columns found
- SMA: STPxx-80-DS-en-11.pdf (https://files.sma.de/downloads/STPxx-80-DS-en-11.pdf) - no model columns found

## Listed, not fetched (robots.txt) (522)

- Growatt: https://en.growatt.com/upload/file/20220808/4e89e43b3290828dc7f7f2edec0e0bbe.pdf
- Growatt: https://en.growatt.com/upload/file/20220808/68d5ede867aea7484d9687e0745c0536.pdf
- Growatt: https://en.growatt.com/upload/file/20220808/8287fbe00a1e650a1819a8f79a068785.pdf
- Growatt: https://en.growatt.com/upload/file/20220808/af734da498d71648a9f45730dfee24fe.pdf
- Growatt: https://en.growatt.com/upload/file/20220808/c7b2d884f7da8b4668d0bf8ca0681707.pdf
- Growatt: https://en.growatt.com/upload/file/20220810/00c7a7463ee42de264c4ea151067e418.pdf
- Growatt: https://en.growatt.com/upload/file/20220810/50aad15b7c0d615142a91967c8f59500.pdf
- Growatt: https://en.growatt.com/upload/file/20220810/c0db02fc576f4c529471b4bf7215a8a5.pdf
- Growatt: https://en.growatt.com/upload/file/20220810/f7d8c07ac4390c5ac54917e1f9036b63.pdf
- Growatt: https://en.growatt.com/upload/file/20220815/4439e28c1f405dc8714fade5d5f51d54.pdf
- Growatt: https://en.growatt.com/upload/file/20220815/451f0378ba5ed12d1e297df9d2d30d86.pdf
- Growatt: https://en.growatt.com/upload/file/20220815/9dae7cd405f75fd98271b1ebbdf4b302.pdf
- Growatt: https://en.growatt.com/upload/file/20220815/a54c6cf629dc9fd752d90ba0d8fb8df1.pdf
- Growatt: https://en.growatt.com/upload/file/20220815/c37098069a9bbf25017540740daf62ea.pdf
- Growatt: https://en.growatt.com/upload/file/20220815/fabe102400775706079203866307399e.pdf
- Growatt: https://en.growatt.com/upload/file/20220816/03f5fb5047bd4c69086e0b82497680d6.pdf
- Growatt: https://en.growatt.com/upload/file/20220816/2f350fa52ba113063eab30a031c0b5da.pdf
- Growatt: https://en.growatt.com/upload/file/20220816/40ca289ac035738b6cffe442ef0fda15.pdf
- Growatt: https://en.growatt.com/upload/file/20220816/594f1a13d8b6c6c0f1b12093777f9dbd.pdf
- Growatt: https://en.growatt.com/upload/file/20220816/68c3b3cec16da87c1a93daaa23bdaaec.pdf
- Growatt: https://en.growatt.com/upload/file/20220816/7e05b02071049f524efe9d49d1806154.pdf
- Growatt: https://en.growatt.com/upload/file/20220816/dc4f69c63c2d7a24e707fcb1b42be033.pdf
- Growatt: https://en.growatt.com/upload/file/20220817/1b2ced1486df2c5e25044a3a19da5724.pdf
- Growatt: https://en.growatt.com/upload/file/20220817/5f367702cf310860d42700eecb744c36.pdf
- Growatt: https://en.growatt.com/upload/file/20220817/80c03ee6209c5544b4b3a59d9c1393f8.pdf
- Growatt: https://en.growatt.com/upload/file/20220817/c1569dff7fe26c811106077d40698d71.pdf
- Growatt: https://en.growatt.com/upload/file/20220817/f3f99667da9179aa00cf6fb59d830062.pdf
- Growatt: https://en.growatt.com/upload/file/20220823/f3b647099a179a292c5dbf5d1ea8d394.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/0210e7d291a337185d1b54533c7c3642.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/0e0fa5f03da67138261b876a9cdd203b.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/145564b9ae88354bdcd62bf6432eb645.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/17c7aaab760ec08e5acdc414eaf5dca7.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/5d7eb880e5e58a75c596a0bec70cfd88.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/61837c696c37b5ee9ea5a2d4274f914a.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/8480bfa505a8823f608470839c5232b1.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/863273b45027b9ff00001af243522610.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/adf6a62d8b003dd95ea8865b10e8b3dc.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/aebc565168ba06b282b2f73355de71de.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/b765faabaa3db69f873b67879d307f2b.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/c16b5efae8c84f9cb8157c8d09f3f904.pdf
- Growatt: https://en.growatt.com/upload/file/20220829/c543fe2e523f0cebaa2a7974aa973451.pdf
- Growatt: https://en.growatt.com/upload/file/20220830/a80748ad36e5b7ff5f4b307ad5db5d16.pdf
- Growatt: https://en.growatt.com/upload/file/20220830/c5eeb6a497d831f2a043d350f231a016.pdf
- Growatt: https://en.growatt.com/upload/file/20220830/fd17c69ae08eb5b887257991eaf7d03f.pdf
- Growatt: https://en.growatt.com/upload/file/20220901/d06f9144674e2080c53c1d39a8bc38e2.pdf
- Growatt: https://en.growatt.com/upload/file/20221227/ab6a0cf334d6c502bd1cf14d9ee18e5e.pdf
- Growatt: https://en.growatt.com/upload/file/20221227/cec8ced598957d5caa657d3804021d68.pdf
- Growatt: https://en.growatt.com/upload/file/20230312/f87f6c8de740594c6e09e42b8b340614.pdf
- Growatt: https://en.growatt.com/upload/file/20230313/673f00f1e562bb73df6df89126401fc3.pdf
- Growatt: https://en.growatt.com/upload/file/20230409/57eb2452074e051ad31f755fa2c04f7b.pdf
- Growatt: https://en.growatt.com/upload/file/20230409/cb6215c166576e40064427dd45ea7f6d.pdf
- Growatt: https://en.growatt.com/upload/file/20230420/f2d2331e6fab8d67c6babb4876632136.pdf
- Growatt: https://en.growatt.com/upload/file/ACE%20261H-2H_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/ACE_209H-2H_Datasheet_EN_202405.pdf
- Growatt: https://en.growatt.com/upload/file/ACE_209H-2H_Datasheet_EN_2026.pdf
- Growatt: https://en.growatt.com/upload/file/ALP%2010.0L-B1_Datasheet_202611.pdf
- Growatt: https://en.growatt.com/upload/file/ALP%2020.0L-B1_Datasheet_202611.pdf
- Growatt: https://en.growatt.com/upload/file/ALP%205.5L-B1_Datasheet_202611.pdf
- Growatt: https://en.growatt.com/upload/file/ALP_18.0L-B1_Datasheet_Preliminary%20Version_20261106.pdf
- Growatt: https://en.growatt.com/upload/file/ALP_18.0L-B2_Datasheet_Preliminary%20Version_20261111.pdf
- Growatt: https://en.growatt.com/upload/file/ALP_LV_Battery_Datasheet_EN%20_202606.pdf
- Growatt: https://en.growatt.com/upload/file/ALP_LV_Battery_Datasheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/ALP_LV_Battery_System_Datasheet_EN_202309.pdf
- Growatt: https://en.growatt.com/upload/file/APX%205.0-30.0M-S3-2.0_Datasheet_202609_EN.pdf
- Growatt: https://en.growatt.com/upload/file/APX%207.0-49.0M-S3-Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/APX_129-200kWh_EU_Commercial_Battery_Datasheet_EN_202307.pdf
- Growatt: https://en.growatt.com/upload/file/APX_129-200kWh_US_Datasheet_EN_202309.pdf
- Growatt: https://en.growatt.com/upload/file/APX_129~200kWh_EU_Datasheet_EN_202309.pdf
- Growatt: https://en.growatt.com/upload/file/APX_129~200kWh_US_Commercial_Battery_Datasheet_EN_202307.pdf
- Growatt: https://en.growatt.com/upload/file/APX_71-114kWh_EU_Commercial_Battery_Datasheet_EN_202307.pdf
- Growatt: https://en.growatt.com/upload/file/APX_71~114kWh_US_Commercial_Battery_Datasheet_EN_202307.pdf
- Growatt: https://en.growatt.com/upload/file/APX_71~114kWh_US_Datasheet_EN_202309.pdf
- Growatt: https://en.growatt.com/upload/file/APX_86-114kWh_EU_Datasheet_EN_202306.pdf
- Growatt: https://en.growatt.com/upload/file/APX_86kWh~114kWh_US_Datasheet_EN_202309.pdf
- Growatt: https://en.growatt.com/upload/file/APX_86~114kWh_US_Commercial_Battery_Datasheet_EN_202307.pdf
- Growatt: https://en.growatt.com/upload/file/APX_HV_Battery-S0_(MIN-XH)_Datasheet_EN_202405.pdf
- Growatt: https://en.growatt.com/upload/file/APX_HV_Battery-S1_S2_(MOD-XH(BP)_MID-XH)_Datasheet_EN_202405.pdf
- Growatt: https://en.growatt.com/upload/file/APX_HV_Battery_Datasheet_EN_202307.pdf
- Growatt: https://en.growatt.com/upload/file/APX_HV_Battery_V2-S3_Datasheet_EN_202501.pdf
- Growatt: https://en.growatt.com/upload/file/APX_HV_Battery_V2-S4_Datasheet_EN_202501.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_2.5H-A2_Battery_Datasheet.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_2.5H-A2_Battery_Datasheet_202412.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_2.5H-A2_Battery_Datasheet_202506.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_2.5L-A2_Battery_Datasheet_202412.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_HV_Battery_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_HV_Battery_System_Datasheet_EN_202306.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_HV_Battery_System_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_LV_Battery_System_Datasheet_EN_202306.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_LV_Battery_System_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_XH_Battery_System_Datasheet_EN_202306.pdf
- Growatt: https://en.growatt.com/upload/file/ARK_XH_Battery_System_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/ARO-US_Datasheet_EN_202305.pdf
- Growatt: https://en.growatt.com/upload/file/ARO_HV-US_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/ATS-US_Datasheet_EN_202305.pdf
- Growatt: https://en.growatt.com/upload/file/AXE%2030.0~60.0H-2HC-S1_EU_Datasheet_EN_202504.pdf
- Growatt: https://en.growatt.com/upload/file/AXE%2030.0~60.0H-2HR-S1_EU_Datasheet_EN_202504.pdf
- Growatt: https://en.growatt.com/upload/file/AXE%2050.0&60.0H-1HT-S1_EU_Datasheet_EN_202502.pdf
- Growatt: https://en.growatt.com/upload/file/AXE%2050.0&60.0H-1HT-S1_EU_Datasheet_EN_202504.pdf
- Growatt: https://en.growatt.com/upload/file/AXE%2075.0H-1HR-E1%20_Datasheet_EN.pdf
- Growatt: https://en.growatt.com/upload/file/AXE%2080~261H-2HS-S1%20Datasheet_EN_202609.pdf
- Growatt: https://en.growatt.com/upload/file/AXE%2088-286H-2HS-S1_Datasheet_EN_202610(AP&MEA&LA%20Ver).pdf
- Growatt: https://en.growatt.com/upload/file/AXE%2088-286H-2HS-S1_Datasheet_EN_202610(EU%20Ver).pdf
- Growatt: https://en.growatt.com/upload/file/AXE_30.0~60.0H-1HC-E1_EU_Datasheet_EN_202410.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_30.0~60.0H-1HR-E1_EU_Datasheet_EN_202410.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_30.0~60.0H-2HC-E1_EU_Datasheet_EN_202410.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_30.0~60.0H-2HR-E1_EU_Datasheet_EN_202410.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_30.0~60.0H-CE1_EU_Datasheet_EN_202409.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_30.0~60.0H-RE1_EU_Datasheet_EN_202409.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_30~65H-1H-E1_Datasheet_EN_202403.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_5.0L_Modular_Battery_Datasheet_EN_202305.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_5.0L_Modular_Battery_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_5.0L_Modular_Battery_New_Datasheet_EN_202412.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_5.0L_Modular_Battery_New_Datasheet_EN_202506.pdf
- Growatt: https://en.growatt.com/upload/file/AXE_50.0&60.0H-1HT-E1_EU_Datasheet_EN_202410.pdf
- Growatt: https://en.growatt.com/upload/file/C&I%20WIT%20125~166K-XHU%20Hybrid%20Inverter%20+%20ACE%20261H-2H%20Battery%20System%20Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/C&I%20WIT%20125~166kW%20Hybrid%20Inverter%20+%20AXE%2088~286H-2H%20Battery%20System%20Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/C&I%20WIT%2063~125kW%20Hybrid%20Inverter%20+%20AXE%2080~261H-2H%20Battery%20System%20Datasheet_EN_202610.pdf
- Growatt: https://en.growatt.com/upload/file/C&I%20WIT%2063~125kW%20Hybrid%20Inverter%20+%20AXE%2088~286H-2H%20Battery%20System%20Datasheet_EN_202610.pdf
- Growatt: https://en.growatt.com/upload/file/Datasheet_AURA%205000_20260409.pdf
- Growatt: https://en.growatt.com/upload/file/Datasheet_NODE%205000_202606.pdf
- Growatt: https://en.growatt.com/upload/file/EU_SYN_400E-30_Datasheet_EN_202306.pdf
- Growatt: https://en.growatt.com/upload/file/EU_SYN_450-680U_Datasheet_EN_202306.pdf
- Growatt: https://en.growatt.com/upload/file/EU_SYN_600E-30_Datasheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/EU_SYN_600E-30_Datasheet_EN_202409.pdf
- Growatt: https://en.growatt.com/upload/file/Future-H_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/Future-H_Series_Datasheet-2510.pdf
- Growatt: https://en.growatt.com/upload/file/Future-H_Series_Datasheet_202309.pdf
- Growatt: https://en.growatt.com/upload/file/Future-V_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/Future-V_Series_Datasheet_2406.pdf
- Growatt: https://en.growatt.com/upload/file/GBLI6532_Datasheet_EN_202305.pdf
- Growatt: https://en.growatt.com/upload/file/GBLI6532_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/GPRS-F_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/GroBoost_Datasheet_202308.pdf
- Growatt: https://en.growatt.com/upload/file/GroHomeManager-X_Datasheet_202510.pdf
- Growatt: https://en.growatt.com/upload/file/GroPIug-BR_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/GroPIug-EU_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/GroPIug-X_Datasheet_20250225.pdf
- Growatt: https://en.growatt.com/upload/file/GroPanel-EU_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/GroPanel-US_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/GroPlug-EK_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/GroThermostat_Datasheet_EN_202305.pdf
- Growatt: https://en.growatt.com/upload/file/Growatt_ShineMaster-X_DataSheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/Growatt_ShineMaster-X_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/HOPE_16.0LM-A1_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/HOPE_16.0LM-A2_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/HOPE_5.0L-B1_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/HOPE_5.0LW-B1_Datasheet-2506.pdf
- Growatt: https://en.growatt.com/upload/file/HOPE_5.0LW-B1_Datasheet-2510.pdf
- Growatt: https://en.growatt.com/upload/file/Hope_14.3L-A1_Datasheet_EN_202409.pdf
- Growatt: https://en.growatt.com/upload/file/Hope_14.3L-R1_Datasheet.pdf
- Growatt: https://en.growatt.com/upload/file/Hope_5.0L-B1_Datasheet_2404.pdf
- Growatt: https://en.growatt.com/upload/file/Hope_5.0L-P1_Datasheet_202412.pdf
- Growatt: https://en.growatt.com/upload/file/Hope_5.5L-A1_Datasheet_2307.pdf
- Growatt: https://en.growatt.com/upload/file/Hope_5.5L-A1_Datasheet_EN_202401.pdf
- Growatt: https://en.growatt.com/upload/file/INFINITY%201000%20Pro_Datasheet.pdf
- Growatt: https://en.growatt.com/upload/file/INFINITY_1000_Datasheet_202509.pdf
- Growatt: https://en.growatt.com/upload/file/MAC_50-70KTL3-LV-MV_Datasheet_EN_202305.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_100-125KTL3-X2_LV_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_100-125KTL3-X_LV_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_100~125KTL3-X2_LV_Datasheet_202308.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_124-150KTL3-X2_MV_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_124-150KTL3-X_MV_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_124~150KTL3-X2_MV_Datasheet_202308.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_150KTL3-X_LV_Datasheet_202412.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_185~253K_TL3-X_HV_Datasheet_202507.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_320-350K-X_Datasheet_202601.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_320~350K-X_Datasheet_202507.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_320~350K-X_Datasheet_202609.pdf
- Growatt: https://en.growatt.com/upload/file/MAX_50-80KTL3_LV_Datasheet_202305.pdf
- Growatt: https://en.growatt.com/upload/file/MIC_1000~3300TL-X2(Pro)_Datasheet_EN_202509.pdf
- Growatt: https://en.growatt.com/upload/file/MIC_750~3300TL-X_Datasheet.pdf
- Growatt: https://en.growatt.com/upload/file/MID%2011-30KTL3-XH_Datasheet_EN.pdf
- Growatt: https://en.growatt.com/upload/file/MID%2029.9~50K-HU_Datasheet_EN_202607.pdf
- Growatt: https://en.growatt.com/upload/file/MID%2029.9~50KTL3-HU_Datasheet_Battery%20Compatibility_EN.pdf
- Growatt: https://en.growatt.com/upload/file/MID_15-25KTL3-X_Datasheet_EN_202309.pdf
- Growatt: https://en.growatt.com/upload/file/MID_15-25KTL3-X_Datasheet_EN_202505.pdf
- Growatt: https://en.growatt.com/upload/file/MID_15-36KTL3-X3_LV_Datasheet_EN_202608.pdf
- Growatt: https://en.growatt.com/upload/file/MID_17-30KTL3-X2_Datasheet_EN_202411.pdf
- Growatt: https://en.growatt.com/upload/file/MID_25~40KTL3-X_EU_Datasheet_EN_202310.pdf
- Growatt: https://en.growatt.com/upload/file/MID_30~50KTL3-X2_Datasheet_202307.pdf
- Growatt: https://en.growatt.com/upload/file/MID_36-60KTL3-X3_Datasheet_EN_202608.pdf
- Growatt: https://en.growatt.com/upload/file/MID_50-70KTL3-X3_MV_Datasheet_EN_202608.pdf
- Growatt: https://en.growatt.com/upload/file/MIN%202500~6000%20TL-XH2_Datasheet_202607.pdf
- Growatt: https://en.growatt.com/upload/file/MINA%20All-In-One%20ESS%20EU_Datasheet_202609_EN.pdf
- Growatt: https://en.growatt.com/upload/file/MINA_All-in-One_Wide_Version_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_2500-6000TL-XA_Datasheet_202208.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_2500-6000TL-X_Datasheet_Jodan.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_2500~6000_TL-XH_Datasheet_202208.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_2500~6000_TL-X_Datasheet_202208.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_3000-7600TL-XH-US_Canada_Version_Datasheet_EN_202502.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_3000-7600TL-XH-US_Datasheet_EN_202502.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_4200~5000TL-X2(Pro%20E)_Datasheet_EN_202509.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_4200~6000TL-X2(Pro)_Datasheet_EN_202509.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_7000-10000_TL-X_Datasheet_202201.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_7000~10000TL-X2_datasheet.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_8200-11400TL-XH-US_Canada_Version_Datasheet_EN_202502.pdf
- Growatt: https://en.growatt.com/upload/file/MIN_8200-11400TL-XH-US_Datasheet_EN_202502.pdf
- Growatt: https://en.growatt.com/upload/file/MOD%2010-15KTL3-HU_Datasheet_EN_202608.pdf
- Growatt: https://en.growatt.com/upload/file/MOD%203000~10000TL3-XH-BP_Datasheet_EN_202608.pdf
- Growatt: https://en.growatt.com/upload/file/MOD%203000~9000TL3-HU_Datasheet_EN_202608.pdf
- Growatt: https://en.growatt.com/upload/file/MODA%20All-In-One%20ESS_Datasheet_202609_EN.pdf
- Growatt: https://en.growatt.com/upload/file/MODA_All-In-One_Wide_Version_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_10-15KTL3-X3_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_10~15KTL3-X_Datasheet_202111.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_17-33KTL3-X3_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_3000-10000TL3-XH_Datasheet_202209.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_3000-9000TL3-HU_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_3000-9000TL3-X3_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_3000~6000TL3-X2(Pro)_Datasheet_EN_202411.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_3000~6000TL3-X2(Pro)_Datasheet_EN_202509.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_3000~9000TL3-X_Datasheet_202111.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_7-15KTL3-X2_Pro_Datasheet_EN_202610.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_7~15KTL3-X2(Pro)_Datasheet_EN_202411.pdf
- Growatt: https://en.growatt.com/upload/file/MOD_7~15KTL3-X2(Pro)_Datasheet_EN_202509.pdf
- Growatt: https://en.growatt.com/upload/file/NEO_1600~2000M-X_Datasheet_EN_202507.pdf
- Growatt: https://en.growatt.com/upload/file/NEO_1600~2500M-X2_LoRa_Datasheet_EN_202507.pdf
- Growatt: https://en.growatt.com/upload/file/NEO_1600~2500M-X2_WiFi_Datasheet_EN_202507.pdf
- Growatt: https://en.growatt.com/upload/file/NEO_2000M-X_datasheet_EN_202306.pdf
- Growatt: https://en.growatt.com/upload/file/NEO_600~1000M-X_Datasheet_LoRa_202510.pdf
- Growatt: https://en.growatt.com/upload/file/NEO_600~1000M-X_Datasheet_WiFi_202510.pdf
- Growatt: https://en.growatt.com/upload/file/NEO_600~1000M-X_LoRa_Datasheet_EN_202507.pdf
- Growatt: https://en.growatt.com/upload/file/NEO_600~1000M-X_WiFi_Datasheet_EN_202507.pdf
- Growatt: https://en.growatt.com/upload/file/NOAH_2000_Datasheet_EN_202405.pdf
- Growatt: https://en.growatt.com/upload/file/NOAH_2000_Datasheet_EN_202411.pdf
- Growatt: https://en.growatt.com/upload/file/NOAH_2000_Datasheet_EN_202509.pdf
- Growatt: https://en.growatt.com/upload/file/Nexa%202000_Datasheet_202504.pdf
- Growatt: https://en.growatt.com/upload/file/Nexa%202000_Datasheet_20251009.pdf
- Growatt: https://en.growatt.com/upload/file/RISE%20261H-XH_Datasheet_EN_202610.pdf
- Growatt: https://en.growatt.com/upload/file/SC_4860-48120-MPV_Datasheet_EN_202208.pdf
- Growatt: https://en.growatt.com/upload/file/SC_4860-48120_Datasheet_EN_202109.pdf
- Growatt: https://en.growatt.com/upload/file/SPA_3000-6000TL-AUB_Datasheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/SPA_3000-6000TL-AU_Datasheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/SPA_4000-10000TL3_BH-UP_Datasheet_202208.pdf
- Growatt: https://en.growatt.com/upload/file/SPE%2015KTL3_HVM_Datasheet_2603.pdf
- Growatt: https://en.growatt.com/upload/file/SPE%203500~7000TL%20HVM-G2%20_Datasheet_2603.pdf
- Growatt: https://en.growatt.com/upload/file/SPE_15KTL3_HVM_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPE_15KTL3_HVM_Datasheet_EN_202603.pdf
- Growatt: https://en.growatt.com/upload/file/SPE_3500-6000TL_HVM-G2_DataSheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/SPE_3500-6000TL_HVM-G2_DataSheet_EN_202409.pdf
- Growatt: https://en.growatt.com/upload/file/SPE_3500-6000TL_HVM-G2_DataSheet_EN_202410.pdf
- Growatt: https://en.growatt.com/upload/file/SPE_3500-7000TL_HVM-G2_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPE_3500~7000TL_HVM-G2_Datasheet-2511.pdf
- Growatt: https://en.growatt.com/upload/file/SPF%204000TL%20HVM-24G2_Datasheet_2611.pdf
- Growatt: https://en.growatt.com/upload/file/SPF%206000ES%20-%20H_datasheet_20260427.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_2000-5000TL_HVM_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_2000-5000TL_HVM_Datasheet_EN_202204.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_3000-6000T_HVM-G2_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_3000-6000_HVM-G2_Datasheet_202411.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_3000TL_LVM-ES_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_3000TL_LVM-ES_Datasheet_EN_202108.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_3000TL_LVM_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_3000TL_LVM_Datasheet_EN_202108.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_3500-5000TL_HVM-Pro_Datasheet_EN_202208.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_4-12KT_HVM-MPV_Datasheet_202502.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_4-12KT_HVM_Datasheet_EN_202208.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_4000-12000T_DVM-MPV_Datasheet_EN_202305.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_4000-12000T_DVM_Datasheet_EN_202108.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_4000-12000T_HVM-MPV_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_4000-18000T%20DVM_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_4000-18000T_DVM-MPV_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_4000_18000T_DVM_MPV_Datasheet_2303.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_6000T_DVM-G2_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPF_6000T_DVM-G2_Datasheet.pdf
- Growatt: https://en.growatt.com/upload/file/SPH_10000TL-HU_Datasheet_EN_202505.pdf
- Growatt: https://en.growatt.com/upload/file/SPH_3000-6000TL-HUB_Datasheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/SPH_3000-6000TL-HU_Datasheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/SPH_3000-6000TL_BL-UP_Datasheet_202303.pdf
- Growatt: https://en.growatt.com/upload/file/SPH_3000-6000TL_BL-UP_Datasheet_202604.pdf
- Growatt: https://en.growatt.com/upload/file/SPH_4000-10000TL3_BH-UP_Datasheet_EN.pdf
- Growatt: https://en.growatt.com/upload/file/SPH_4000-10000TL3_BH_UP_Datasheet_202208.pdf
- Growatt: https://en.growatt.com/upload/file/SPI_3000-22000_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPI_3000-22000_Datasheet_EN_202109.pdf
- Growatt: https://en.growatt.com/upload/file/SPI_750-4000TL2-HV_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/SPI_750-4000TL2-HV_Datasheet_EN_202205.pdf
- Growatt: https://en.growatt.com/upload/file/SPM%2016000~20000TL-HU_Datasheet_EN_202609.pdf
- Growatt: https://en.growatt.com/upload/file/SPM-2CT-C_datasheet_202601.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_10000-12000TL-HU2_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_2500-6000TL-HU2_Datasheet_EN_202608.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_2500-6000TL-HU2_Datasheet_EN_202609.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_2500-6000TL-HU2_Datasheet_EN_202610.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_2500-6000TL-HU2_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_2500-8000TL-HU2_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_3000-6000TL-HU_Datasheet_EN_202601.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_3000-6000TL-HU_Datasheet_Pakistan_Version%20201511.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_8000-10000TL-HU2_Datasheet_EN_202609.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_8000-10000TL-HU2_Datasheet_EN_202610.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_8000-10000TL-HU2_Datasheet_EN_202611.pdf
- Growatt: https://en.growatt.com/upload/file/SPM_8000-10000TL-HU_Datasheet_EN_202601.pdf
- Growatt: https://en.growatt.com/upload/file/SYN_100-XH-30_Datasheet_EN_202310.pdf
- Growatt: https://en.growatt.com/upload/file/SYN_100-XH-30_Datasheet_EN_202612.pdf
- Growatt: https://en.growatt.com/upload/file/SYN_200-XH-US-13A_Datasheet_EN_202402.pdf
- Growatt: https://en.growatt.com/upload/file/SYN_200-XH-US_Datasheet_EN_202403.pdf
- Growatt: https://en.growatt.com/upload/file/SYN_360-680U-US_Datasheet_EN_202307.pdf
- Growatt: https://en.growatt.com/upload/file/SYN_50-XH-10+Datasheet_EN_202310.pdf
- Growatt: https://en.growatt.com/upload/file/SYN_50-XH-10_Datasheet_EN_202412.pdf
- Growatt: https://en.growatt.com/upload/file/SYN_50-XH-30_Datasheet_EN_202310.pdf
- Growatt: https://en.growatt.com/upload/file/Shine4G-F_Datasheet-2509.pdf
- Growatt: https://en.growatt.com/upload/file/Shine4G-F_Datasheet_EN_202408.pdf
- Growatt: https://en.growatt.com/upload/file/Shine4G-X_Datasheet_EN_202108.pdf
- Growatt: https://en.growatt.com/upload/file/ShineGPRS-F_Datasheet_EN_202108.pdf
- ... 222 more in the manifest

## Blocked, by rule

- **Huawei** - its terms forbid automated access; never fetched
- **SolarEdge** - knowledge-center.solaredge.com and www.solaredge.com answer 403 to /robots.txt and to every page (Cloudflare); the watch's rule reads a 403 on robots.txt as disallowed. No PDF path was found that answers without the challenge; not bypassed
- **Sigenergy** - www.sigenergy.com/robots.txt allows crawling, but /en/support/download is a JavaScript app (the plain URL is 404) and the product pages' /en/download-center-pdf/<id> links answer HTML, not a PDF; no PDF reachable by direct URL. Not pursued
- **Growatt files** - en.growatt.com/robots.txt disallows /upload/, where every sheet lives; the listing (/support/download/datasheet) is allowed, so the sheets are listed in the manifest with route `robots` and fetched by hand
- **Hoymiles files** - www.hoymiles.com has no robots.txt (allowed) and its download centre is listed in full; each /downloads/<x>.html refreshes to w3oss.hoymiles.com, whose /robots.txt answers 403 - under the same rule as SolarEdge the file host is disallowed. RFC 9309 reads a 4xx robots.txt as 'unavailable = may crawl'; relaxing the rule in tools/watch/run.py Net.allowed would open this route (an owner's call)

## Log

- hoymiles: 22 series, 68 products, 1098 files listed
