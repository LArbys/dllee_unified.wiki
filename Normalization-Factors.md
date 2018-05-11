* WARNING: These are just notes right now, but official/vetted numbers *

Values use Zarko's tool. Unsure if it properly accounts for file merger. Also, need to remove files that are unprocessed.

# Factors

## Scaling histograms/totals made from EXTBNB sample to the MCC8.6/MCC8.5 BNB 5e19 Sample

    S = [ED1CNT_w_cuts of BNB5e19]/[EXT from EXTBNB]
    S = (10764816)/(18341310)
    S = 0.586916

accounting for processing failures

    S = (10764816 - 728164 )/( 18341310 - 781451 )
    S = 0.5715679152

## Scaling MC histograms/total made from MCC8.4 Cocktail Sample to MCC8.6/MCC8.5 BNB 5e19 Sample

    S = [POT of BNB 5e19 sample]/[POT of cocktail sample]
    S = [4.827e+19]/[2.1614250930319078e20]
    S = 0.22332488

accounting for processing failures

    S = (4.827e+19 - 3.336e+18 )/(2.1614250930319078e20)
    S = 0.20789062


# test4 Factors

```
DATA_SCALE  = float(3751) # how many processed files
DATA_SCALE /= float(4063) # how many bnb files

print "DATA_SCALE = %0.2f"%(DATA_SCALE)

E1DNCNT  = float(10764816) # wcuts...
E1DNCNT_SCALE = E1DNCNT*DATA_SCALE

DATA_POT = float(4.829e19)
DATA_POT_SCALE = DATA_POT*DATA_SCALE

print "DATA_POT_SCALE = %0.2fe19"%(DATA_POT_SCALE/float(1e19))

EXT_SCALE  = float(2005) # number of files we have
EXT_SCALE /= float(2410) # number of files from zarko

EXT_POT_SCALE  = E1DNCNT_SCALE        # E1DNCNT for bnb scaled
EXT_POT_SCALE /= (18341310*EXT_SCALE) # EXT for extbnb

print "EXT_POT_SCALE = %0.2f"%(EXT_POT_SCALE)

MC_POT_SCALE   = float(DATA_POT_SCALE) # what I want
MC_POT_WANTED  = float(2.1614250930319078e20) # what I think the MC pot is
MC_POT_WANTED /= float(154516.0)  # number of total events
MC_POT_WANTED *= float(154240.0)  # number of total events I HAVE
MC_POT_SCALE  /= MC_POT_WANTED

print "MC_POT_SCALE  = %0.2f"%(MC_POT_SCALE)
```

Note my `EXT_POT_SCALE` is higher than Taritree's by about 10 percent...
```
DATA_SCALE = 0.92         # not actually scaling, just want to know what fraction made it through production
DATA_POT_SCALE = 4.46e19  # this is the POT we scale to
EXT_POT_SCALE = 0.65
MC_POT_SCALE  = 0.21
```
Do not forget to flux reweight the MC sample. The test4 folder contains the event weight for the cocktail sample:
`mcc8v4_cocktail_flux_rw.root`

# Transferred Samples

## BNB 5e19 Sample

### prod_larcv_optfilter_bnb_v11_mcc8 (ignore this -- just for Taritree)

```
[ tmw@uboonebuild01 dlprod_test ]$ python /uboone/app/users/tmw/projects/dlprod_test/datainfo/getDataInfo.py -d prod_larcv_optfilter_bnb_v11_mcc8
Definition prod_larcv_optfilter_bnb_v11_mcc8 contains 3896 files
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
      11382444       5657517       5667423     2.313e+19      2.31e+19         89973     4.239e+17     4.233e+17
```
### prod_larcv_optfilter_bnb_unblind_v11_mcc8 (The MCC8v6 BNB5e19 Sample)

```
[ tmw@uboonebuild01 dlprod_test ]$ python ../../projects/dlprod_test/datainfo/getDataInfo.py --file-list transfered_prod_larcv_optfilter_bnb_v11_unblind_mcc8.txt 
Read 4063 lines from transfered_prod_larcv_optfilter_bnb_v11_unblind_mcc8.txt
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
       5728245      11262018      11266594     4.829e+19     4.823e+19      10764816     4.827e+19     4.822e+19
```

### prod_larcv_optfileter_bnb_unblind_v11_mcc8 (Successful MCC8v6 TEST5 Files Only)

```
[ tmw@uboonebuild01 normfiles ]$ python ../datainfo/getDataInfo.py -v 2 --file-list dblist_mcc8v6_bnb5e19_test5_onlyfiles.txt 
Read 3750 lines from dblist_mcc8v6_bnb5e19_test5_onlyfiles.txt
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
       5253803      10396071      10400357     4.481e+19     4.476e+19       9903618     4.435e+19     4.429e+19
```


## Run 1 EXTBNB (The MCC8v6 EXTBNB sample)

Note: only processed a partial sample. This is run data for only those files that have been transferred to Tufts.

Totals calculated using `-v 2` flag.

```
[ tmw@uboonebuild01 normfiles ]$ ./getDataInfo.py  -v 2 --file-list transfered_prod_larcv_optfilter_extbnb_v11_mcc8.txt 
Read 2410 lines from transfered_prod_larcv_optfilter_extbnb_v11_mcc8.txt
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
      18348954        585369       2273701     9.795e+17     9.794e+17        313507     8.524e+17     8.523e+17
```

Calculated using version 1.

```
[ tmw@uboonebuild01 dlprod_test ]$ python /uboone/app/users/tmw/projects/dlprod_test/datainfo/getDataInfo.py --file-list transfered_prod_larcv_optfilter_extbnb_v11_mcc8.txt
Read 2410 lines from transfered_prod_larcv_optfilter_extbnb_v11_mcc8.txt
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
      18341310        585369       2272302     9.795e+17     9.794e+17             0             0             0
Warning!! BNB data for some of the requested runs/subruns is not in the database.
Runs missing BNB data (number of subruns missing the data): 8192 (34),8193 (20),8194 (33),8195 (5),8196 (5),8197 (44),8198 (35),8199 (9),8200 (56),8204 (1),8205 (48),8206 (24),8207 (33),8208 (53),8209 (29),8210 (7),8211 (10),8212 (11),8213 (52),8214 (7),8215 (58),8216 (32),8219 (37),8221 (29),8223 (7),8224 (22),8225 (1),8226 (38),8227 (10),8228 (3),8229 (3),8113 (41),8232 (3),8233 (4),8234 (6),8235 (25),8236 (57),8238 (19),8239 (24),8240 (20),8241 (7),8242 (19),8115 (16),8246 (1),8248 (20),8249 (3),8250 (34),8253 (100),8254 (16),8255 (11),8257 (70),8259 (20),8261 (7),8263 (6),8264 (159),8265 (26),8266 (51),8267 (121),8268 (321),8269 (177),8270 (4),8272 (146),8273 (32),8274 (207),8275 (158),8276 (4),8277 (128),8278 (60),8279 (55),8280 (14),8281 (8),8282 (2),8283 (26),8284 (62),8285 (10),8286 (4),8287 (10),8288 (185),8289 (64),8291 (122),8292 (14),8293 (1),8295 (128),8296 (70),8297 (180),8298 (54),8299 (61),8300 (127),8301 (144),8302 (28),8303 (2),8306 (109),8307 (67),8309 (175),8310 (29),8311 (154),8312 (154),8313 (9),8314 (188),8315 (101),8316 (161),8231 (6),7976 (58),7984 (59),7994 (10),8008 (57),8009 (29),8014 (30),8022 (58),8165 (4),8034 (30),8039 (58),8040 (30),8041 (29),8042 (19),8043 (77),8044 (249),8045 (52),8046 (136),8047 (54),8048 (11),8049 (20),8050 (284),8051 (7),8052 (21),8053 (4),8055 (8),8056 (4),8062 (28),8063 (39),8065 (116),8066 (40),8067 (33),8068 (71),8069 (51),8070 (116),8071 (36),8072 (124),8073 (8),8074 (14),8075 (94),8076 (8),8077 (123),8078 (34),8079 (10),8081 (60),8082 (22),8083 (4),8084 (4),8085 (17),8086 (102),8087 (50),8088 (50),8089 (52),8090 (30),8091 (8),8092 (13),8093 (29),8094 (26),8095 (5),8096 (41),8097 (11),8098 (45),8099 (12),8100 (55),8101 (1),8102 (16),7592 (76),7593 (12),7594 (15),7595 (1),8109 (53),8110 (57),8112 (41),7601 (11),8114 (40),7603 (1),8116 (27),8117 (39),8118 (10),8119 (29),8121 (15),8133 (3),8134 (2),8136 (3),8137 (6),8138 (45),8140 (6),8141 (15),8142 (26),8143 (12),8144 (38),8145 (6),8146 (6),8147 (39),8148 (41),8149 (12),8150 (1),8151 (1),8152 (2),8153 (1),8154 (1),8155 (24),8156 (54),8157 (12),8158 (51),8159 (12),8160 (29),8161 (3),8162 (17),7590 (63),8167 (5),8169 (4),8176 (5),8177 (2),8178 (29),8179 (12),8180 (55),8182 (44),8183 (58),8184 (48),8185 (3),8187 (4),8189 (1),8191 (3),
```

# Source Reco Samples

## RUN 1 NUMU-SELECTED/UNBLINDED FOR NEUTRINO 2018

(note, used -v2 flag)

```
[ tmw@uboonebuild01 dl_potcalc ]$ ./getDataInfo.py -v2 --file-list run1numu_processedlist.txt 
Read 19006 lines from run1numu_processedlist.txt
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
      35548164      41688742      41849070     1.751e+20     1.749e+20      38658855     1.733e+20      1.73e+20
```


## Run 1 BNB

```
[ tmw@uboonebuild01 dlprod_test ]$ python /uboone/app/users/tmw/projects/dlprod_test/datainfo/getDataInfo.py -d prod_reco_optfilter_bnb_v11_mcc8
Definition prod_reco_optfilter_bnb_v11_mcc8 contains 19188 files
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
      36298206      42787046      42951111     1.799e+20     1.797e+20      30681441     1.392e+20     1.391e+20

Warning!! BNB data for some of the requested runs/subruns is not in the database.
Runs missing BNB data (number of subruns missing the data): 5113 (1),
```

## Run 1: 5e19 (unblind BNB)

```
[ tmw@uboonebuild01 dlprod_test ]$ python /uboone/app/users/tmw/projects/dlprod_test/datainfo/getDataInfo.py -d prod_reco_optfilter_bnb_v11_unblind_mcc8
Definition prod_reco_optfilter_bnb_v11_unblind_mcc8 contains 4110 files
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
       5888530      11578672      11583581     4.963e+19     4.957e+19      11066504     4.962e+19     4.956e+19
```

## Run 1 EXTBNB

```
[ tmw@uboonebuild01 dlprod_test ]$ python ../../projects/dlprod_test/datainfo/getDataInfo.py -d prod_reco_optfilter_extbnb_v11_mcc8
Definition prod_reco_optfilter_extbnb_v11_mcc8 contains 18281 files
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
      77687836      42784299      46338374     1.775e+20     1.773e+20      29851731     1.354e+20     1.352e+20
Warning!! BNB data for some of the requested runs/subruns is not in the database.
Runs missing BNB data (number of subruns missing the data): 8192 (34),8193 (20),8194 (33),8195 (5),8196 (5),8197 (44),8198 (35),8199 (9),8200 (56),8204 (1),8205 (48),8206 (24),8207 (33),8208 (53),8209 (29),8210 (7),8211 (10),8212 (11),8213 (52),8214 (7),8215 (58),8216 (32),8219 (37),8221 (29),8223 (7),8224 (22),8225 (1),8226 (38),8227 (10),8228 (3),8229 (3),8230 (5),8113 (41),8232 (3),8233 (4),8234 (6),8235 (25),8236 (57),8238 (19),8239 (24),8240 (20),8241 (7),8242 (19),7603 (1),8246 (1),8248 (20),8249 (3),8250 (34),8253 (108),8254 (16),8255 (21),8257 (70),8259 (20),8261 (7),8263 (6),8264 (175),8265 (26),8266 (51),8267 (121),8268 (354),8269 (177),8270 (4),8272 (156),8273 (32),8274 (207),8275 (158),8276 (4),8277 (128),8278 (60),8279 (55),8280 (14),8281 (8),8282 (2),8283 (26),8284 (62),8285 (10),8286 (4),8287 (10),8288 (196),8289 (64),8291 (122),8292 (27),8293 (1),8295 (142),8296 (70),8297 (180),8298 (68),8299 (61),8300 (127),8301 (144),8302 (28),8303 (2),8306 (109),8307 (67),8309 (175),8310 (29),8311 (154),8312 (154),8313 (9),8314 (188),8315 (101),8316 (161),5250 (1),7020 (1),7348 (1),8102 (26),8231 (6),7426 (1),5762 (1),7044 (1),6938 (1),5113 (1),7976 (58),7984 (59),7994 (10),8008 (57),8009 (29),8014 (30),8022 (58),8034 (30),7014 (1),8039 (58),8040 (30),8041 (29),8042 (19),8043 (86),8044 (257),8045 (52),8046 (136),8047 (54),8048 (11),8049 (20),8050 (292),8051 (7),8052 (21),8053 (4),8055 (8),8056 (4),8062 (28),8063 (39),8065 (124),8066 (40),8067 (33),8068 (71),8069 (51),8070 (116),8071 (44),8072 (124),8073 (8),8074 (14),8075 (94),8076 (8),8077 (130),8078 (34),8079 (10),8081 (60),8082 (22),8083 (4),8084 (4),8085 (17),8086 (110),8087 (50),8088 (58),8089 (52),8090 (30),8091 (8),8092 (13),8093 (29),8094 (26),8095 (5),8096 (41),8097 (11),8098 (45),8099 (12),8100 (55),8101 (1),7590 (63),7591 (18),7592 (76),7593 (12),7594 (15),7595 (1),7596 (2),8109 (53),8110 (57),8112 (41),7601 (16),8114 (40),8115 (16),8116 (37),8117 (39),8118 (10),8119 (29),8121 (15),7061 (1),8133 (3),8134 (2),8136 (3),8137 (6),8138 (45),8140 (6),8141 (31),8142 (26),8143 (12),8144 (38),8145 (6),8146 (6),8147 (39),8148 (41),8149 (12),8150 (1),8151 (1),8152 (2),8153 (1),8154 (1),8155 (24),8156 (54),8157 (12),8158 (51),8159 (12),8160 (29),8161 (3),8162 (17),8165 (4),8167 (5),8169 (4),8176 (5),8177 (2),8178 (29),8179 (12),8180 (55),8182 (44),8183 (58),8184 (55),8185 (3),8187 (4),8189 (1),8191 (3),
```

# Failed Job Samples

## MCC8v6 BNB5e19

```
[ tmw@uboonebuild01 normfiles ]$ python ../datainfo/getDataInfo.py --file-list cleaned.txt
Read 186 lines from cleaned.txt
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
        364173        764704        764945     3.337e+18     3.334e+18        728164     3.336e+18     3.333e+18

```

### MCC8v6 EXTBNB

```
[ tmw@uboonebuild01 normfiles ]$ python ../datainfo/getDataInfo.py --file-list extbnb_failed.txt 
Read 83 lines from extbnb_failed.txt
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
        781451         59811        128358     4.619e+16     4.618e+16             0             0             0
Warning!! BNB data for some of the requested runs/subruns is not in the database.
Runs missing BNB data (number of subruns missing the data): 8069 (8),8205 (8),8088 (10),8219 (6),8092 (13),8096 (9),8098 (8),8284 (16),8050 (7),8115 (10),8119 (10),8250 (9),8253 (7),8264 (15),8269 (28),8277 (12),8278 (3),8156 (8),8162 (8),8291 (80),8295 (17),8299 (16),8044 (8),8301 (20),8046 (8),8306 (37),8307 (43),8312 (41),8314 (3),
```