#### Pfizer Define-XML
```
 % find . -name "*.xml" -o -name "*.xsl"
./pd-eua-production-051925/FDA-CBER-2021-5683-1496005-1496178_27034_S1_M5_c4591001-safety-fa-eff-A-define.xml
./pd-eua-production-051925/FDA-CBER-2021-5683-1231491-1231586_27034_S1_M5_c4591001-ia efficacy-A-define.xml
./pd-eua-production-051925/FDA-CBER-2021-5683-1205683-1205788_27034_S1_M5_bnt162-01-A-define.xml
./pd-eua-production-051925/FDA-CBER-2021-5683-1506920-1507033_27034_S1_M5_c4591001-safety-fa-eff-S-define.xml
./pd-eua-production-051925/FDA-CBER-2021-5683-1206227-1206321_27034_S1_M5_bnt162-01-S-define2-0-0.xsl
./pd-eua-production-051925/FDA-CBER-2021-5683-1507034-1507128_27034_S1_M5_c4591001-safety-fa-eff-S-define2-0-0.xsl
./pd-eua-production-051925/FDA-CBER-2021-5683-1231587-1231681_27034_S1_M5_c4591001-ia efficacy-A-define2-0-0.xsl
./pd-eua-production-051925/FDA-CBER-2021-5683-1496179-1496273_27034_S1_M5_c4591001-safety-fa-eff-A-define2-0-0.xsl
./pd-eua-production-051925/FDA-CBER-2021-5683-1241597-1241714_27034_S1_M5_c4591001-ia efficacy-S-define.xml
./pd-eua-production-051925/FDA-CBER-2021-5683-1206106-1206226_27034_S1_M5_bnt162-01-S-define.xml
./pd-eua-production-051925/FDA-CBER-2021-5683-1241715-1241809_27034_S1_M5_c4591001-ia efficacy-S-define2-0-0.xsl
./pd-eua-production-051925/FDA-CBER-2021-5683-1205789-1205883_27034_S1_M5_bnt162-01-A-define2-0-0.xsl
```

```
xsltproc ./pd-eua-production-051925/FDA-CBER-2021-5683-1205789-1205883_27034_S1_M5_bnt162-01-A-define2-0-0.xsl \
         ./pd-eua-production-051925/FDA-CBER-2021-5683-1205683-1205788_27034_S1_M5_bnt162-01-A-define.xml \
         > define/pfizer-eua-bnt162-01-A.html

xsltproc ./pd-eua-production-051925/FDA-CBER-2021-5683-1206227-1206321_27034_S1_M5_bnt162-01-S-define2-0-0.xsl \
         ./pd-eua-production-051925/FDA-CBER-2021-5683-1206106-1206226_27034_S1_M5_bnt162-01-S-define.xml \
         > define/pfizer-eua-bnt162-01-S.html

xsltproc ./pd-eua-production-051925/FDA-CBER-2021-5683-1231587-1231681_27034_S1_M5_c4591001-ia\ efficacy-A-define2-0-0.xsl \
         ./pd-eua-production-051925/FDA-CBER-2021-5683-1231491-1231586_27034_S1_M5_c4591001-ia\ efficacy-A-define.xml \
         > define/pfizer-eua-c4591001-ia-efficacy-A.html

xsltproc ./pd-eua-production-051925/FDA-CBER-2021-5683-1241715-1241809_27034_S1_M5_c4591001-ia\ efficacy-S-define2-0-0.xsl \
         ./pd-eua-production-051925/FDA-CBER-2021-5683-1241597-1241714_27034_S1_M5_c4591001-ia\ efficacy-S-define.xml \
         > define/pfizer-eua-c4591001-ia-efficacy-S.html

xsltproc ./pd-eua-production-051925/FDA-CBER-2021-5683-1496179-1496273_27034_S1_M5_c4591001-safety-fa-eff-A-define2-0-0.xsl \
         ./pd-eua-production-051925/FDA-CBER-2021-5683-1496005-1496178_27034_S1_M5_c4591001-safety-fa-eff-A-define.xml \
         > define/pfizer-eua-c4591001-safety-fa-eff-A.html

xsltproc ./pd-eua-production-051925/FDA-CBER-2021-5683-1507034-1507128_27034_S1_M5_c4591001-safety-fa-eff-S-define2-0-0.xsl \
         ./pd-eua-production-051925/FDA-CBER-2021-5683-1506920-1507033_27034_S1_M5_c4591001-safety-fa-eff-S-define.xml \
         > define/pfizer-eua-c4591001-safety-fa-eff-S.html
```

#### Moderna Define-XML
```
moderna %  % find . -name "*.xml" -o -name "*.xsl"

./md-production-120423/FDA-CBER-2022-908-0015408 to -0015455_125752_S20_M5_mrna-1273-p301_A_D_define2-0-0.xsl
./md-production-120423/FDA-CBER-2022-908-0015360 to -0015407_125752_S20_M5_mrna-1273-p201-d57_A_D_define2-0-0.xsl
./md-production-120423/FDA-CBER-2022-908-0015312 to -0015359_125752_S20_M5_mrna-1273-p201-add1_A_D_define2-0-0.xsl
./md-production-050125/FDA-CBER-2022-1614-3819109-3819203_125752_S3_M5_mrna-1273-p201-d57_A_D_def.xsl
./md-production-050125/FDA-CBER-2022-1614-3820038-3820132_125752_S3_M5_mrna-1273-p201-d57_S_defin.xsl
./md-production-050125/FDA-CBER-2022-1614-3818278-3818372_125752_S27_M5_mrna-1273-p301_S_D_define.xsl
./md-production-050125/FDA-CBER-2022-1614-3818491-3818585_125752_S3_M5_mrna-1273-p201-add1_A_D_de.xsl
./md-production-050125/FDA-CBER-2022-1614-3820765-3820859_125752_S3_M5_mrna-1273-p301_S_define1-0.xsl
./md-production-050125/FDA-CBER-2022-1614-3820197-3820291_125752_S3_M5_mrna-1273-p301_A_D_define2.xsl
./md-production-050125/FDA-CBER-2022-1614-3818965-3819059_125752_S3_M5_mrna-1273-p201-add1_S_defi.xsl
./md-production-060225/FDA-CBER-2022-1614-4147125-4147297_125752_S3_M5_mrna-1273-p201-add1_A_D_de.xml
./md-production-060225/FDA-CBER-2022-1614-4147596-4147730_125752_S3_M5_mrna-1273-p201-d57_S_define.xml
./md-production-060225/FDA-CBER-2022-1614-4147117-4147124_125752_S3_M5_bimo_D_define.xml
./md-production-060225/FDA-CBER-2022-1614-4167992-4168236_125752_S3_M5_mrna-1273-p301_A_D_define.xml
./md-production-060225/FDA-CBER-2022-1614-4147298-4147433_125752_S3_M5_mrna-1273-p201-add1_S_defi.xml
./md-production-060225/FDA-CBER-2022-1614-4174093-4174246_125752_S3_M5_mrna-1273-p301_S_define.xml
./md-production-060225/FDA-CBER-2022-1614-4147434-4147595_125752_S3_M5_mrna-1273-p201-d57_A_D_def.xml
```
```
xsltproc ./md-production-050125/FDA-CBER-2022-1614-3818491-3818585_125752_S3_M5_mrna-1273-p201-add1_A_D_de.xsl \
         ./md-production-060225/FDA-CBER-2022-1614-4147125-4147297_125752_S3_M5_mrna-1273-p201-add1_A_D_de.xml \
         > FDA-CBER-2022-1614_mrna-1273-p201-add1_A_D.html

xsltproc ./md-production-050125/FDA-CBER-2022-1614-3818965-3819059_125752_S3_M5_mrna-1273-p201-add1_S_defi.xsl \
         ./md-production-060225/FDA-CBER-2022-1614-4147298-4147433_125752_S3_M5_mrna-1273-p201-add1_S_defi.xml \
         > FDA-CBER-2022-1614_mrna-1273-p201-add1_S.html

xsltproc ./md-production-050125/FDA-CBER-2022-1614-3819109-3819203_125752_S3_M5_mrna-1273-p201-d57_A_D_def.xsl \
         ./md-production-060225/FDA-CBER-2022-1614-4147434-4147595_125752_S3_M5_mrna-1273-p201-d57_A_D_def.xml \
         > FDA-CBER-2022-1614_mrna-1273-p201-d57_A_D.html

xsltproc ./md-production-050125/FDA-CBER-2022-1614-3820038-3820132_125752_S3_M5_mrna-1273-p201-d57_S_defin.xsl \
         ./md-production-060225/FDA-CBER-2022-1614-4147596-4147730_125752_S3_M5_mrna-1273-p201-d57_S_define.xml \
         > FDA-CBER-2022-1614_mrna-1273-p201-d57_S.html

xsltproc ./md-production-050125/FDA-CBER-2022-1614-3820197-3820291_125752_S3_M5_mrna-1273-p301_A_D_define2.xsl \
         ./md-production-060225/FDA-CBER-2022-1614-4167992-4168236_125752_S3_M5_mrna-1273-p301_A_D_define.xml \
         > FDA-CBER-2022-1614_mrna-1273-p301_A_D.html

xsltproc ./md-production-050125/FDA-CBER-2022-1614-3820765-3820859_125752_S3_M5_mrna-1273-p301_S_define1-0.xsl \
         ./md-production-060225/FDA-CBER-2022-1614-4174093-4174246_125752_S3_M5_mrna-1273-p301_S_define.xml \
         > FDA-CBER-2022-1614_mrna-1273-p301_S.html
