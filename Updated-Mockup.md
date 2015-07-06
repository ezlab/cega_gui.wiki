# Updated mockups
Table view:
![](http://ceggdev.ezlab.org/cega_data/mockup_Update.png)

# Updates:
- Button 'Browse on UCSC', 'link_UCSC_region' for the whole searched region [Issue 20](https://github.com/ezlab/cega_gui/issues/20)
- Download button on top download abilities after selection on the table. I will add a /bed and a /fasta page to handle downloads. [Issue 19](https://github.com/ezlab/cega_gui/issues/19)
- Add image in the row view, The links where precomputed images were taken are available in the json as 'link_image'. This image when clicked on should open a new tab to the 'link_UCSC'
- Add 'Help' icons linking to the help page 
-  Added 4 more columns to the main table. ([Issue 22](https://github.com/ezlab/cega_gui/issues/22))

## Columns:

###  "Chromatin HMM"

In it there will be 9 dots of different colors depending on the values of 9 different features: 'gm12878', 'h1hesc', 'hepg2', 'hmec', 'hsmm', 'huvec', 'k562', 'nhek', 'nhlf'.
The possible values of these 9 features are:
name of value => associated hexadecimal color code
1_Active_Promoter => ff0000
2_Weak_Promoter => ff6969
3_Poised_Promoter => cf0bc6
4_Strong_Enhancer => faca00
5_Strong_Enhancer => faca00
6_Weak_Enhancer => fffc04
7_Weak_Enhancer => fffc04
8_Insulator => 0abefe
9_Txn_Transition => 00b050
10_Txn_Elongation => 00b050
11_Weak_Txn => 99ff66
12_Repressed => 7f7f7f
13_Heterochrom/lo => f5f5f5
14_Repetitive/CNV => f5f5f5
15_Repetitive/CNV => f5f5f5

### DNase 
For this one the score gores from 0 to 1000. The aim is to represent this value as a grayscale zero being a white square, 1000 a black one.

### TFBS
Just displaying a number in the column.

### Other DB
This one is base upon 3 values. 'vista', 'condor' anc 'ucne'. it should show a dark-blue 'V' if vista =1; dark grey C if condor = 1;  dark green U if ucne = 1 .

