# Road network validation: Ottawa Glebe

- Nodes: 1950, edges: 2349, total length: 122.617 km
- Connected components: 20 (largest has 1868 nodes)
- Largest strongly connected component: 1797 nodes
- Dead ends: bbox_edge 97, declared_noexit 13, likely_real 42, suspicious 0, parking 546
- Ramp problems: 0; one-way traps: 0 (plus 0 one-way stubs that simply dead-end, counted under dead ends)
- Defaulted fields: lanes 902, speed_kph 1182, width 2325

## Edge classes

| Class | Edges |
|---|---|
| living_street | 13 |
| motorway | 25 |
| motorway_link | 5 |
| parking | 821 |
| primary | 205 |
| primary_link | 18 |
| residential | 758 |
| secondary | 90 |
| secondary_link | 2 |
| service | 228 |
| tertiary | 145 |
| tertiary_link | 1 |
| unclassified | 38 |

## Connected components

| Nodes | Edges | Likely cause | Classes | Sample names | Sample way ids |
|---|---|---|---|---|---|
| 1868 | 2281 | main network | living_street 13, motorway 25, motorway_link 5, parking 780, primary 205, primary_link 18, residential 748, secondary 90, secondary_link 2, service 222, tertiary 138, tertiary_link 1, unclassified 34 | Aberdeen Street, Adelaide Street, Adeline Street, Applegate Private, Arthur Lane South, Avenue Road, Aylmer Avenue, Bank Street | 4864286, 51474349, 76404787, 76418857, 76418868, 76418888, 76418929, 76418949 |
| 26 | 27 | cut by bbox edge | parking 10, residential 7, service 3, tertiary 7 | Breezehill Avenue North, Gladstone Avenue, Loretta Avenue North | 76419878, 76420408, 76422397, 76422832, 76691681, 76722707, 310836015, 539655061 |
| 10 | 12 | cut by bbox edge | parking 8, unclassified 4 | Brewer Way | 76421007, 550027722, 550027723, 550027724, 550440371 |
| 9 | 8 | cut by bbox edge | parking 6, residential 1, service 1 | Cabot Street | 76729626, 238904300, 549750516, 674710122, 1030830618, 1055787697 |
| 6 | 5 | cut by bbox edge | parking 5 | - | 550922554, 550922556, 550922557 |
| 3 | 2 | cut by bbox edge | parking 2 | - | 315254944, 541997482 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 1240344419 |
| 2 | 1 | cut by bbox edge | residential 1 | Parkhill Circle | 76729818 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 315255260 |
| 2 | 1 | cut by bbox edge | service 1 | - | 336365759 |
| 2 | 1 | cut by bbox edge | service 1 | Transitway | 476627919 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 51474341 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 130329220 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 681869344 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 684640612 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 687215340 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 740990650 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 743693687 |
| 2 | 1 | cut by bbox edge | parking 1 | - | 751967929 |
| 2 | 1 | cut by bbox edge | residential 1 | Louisa Street West | 76418849 |

## Dead ends

### bbox_edge (97)

97 entries; listed in the JSON report only.

### declared_noexit (13)

| Node | Way | Class | Name |
|---|---|---|---|
| 3158728192 | 310449337 | service | - |
| 5824217718 | 615975154 | service | - |
| 7027802236 | 76422521 | service | George Watts Lane |
| 901051386 | 76422832 | residential | Breezehill Avenue North |
| 901052477 | 76421067 | residential | Summershade Private |
| 901053407 | 76421369 | residential | Applegate Private |
| 903986573 | 76730134 | residential | Rideau River Lane |
| 903989288 | 76729651 | residential | Léonard Avenue |
| 903990486 | 76730131 | residential | Clarey Avenue |
| 903992312 | 76730197 | residential | Galt Street |
| 903992556 | 76729341 | residential | Marco Lane |
| 903992929 | 76729555 | residential | Pentry Lane |
| 903993526 | 76728567 | residential | Osborne Street |

### likely_real (42)

42 entries; listed in the JSON report only.

### suspicious (0)

none

### parking (546)

| Node | Way | Class | Name |
|---|---|---|---|
| 0 | 1240344419 | parking | - |
| 0 | 228160485 | parking | - |
| 0 | 804759057 | parking | - |
| 0 | 81047578 | parking | - |
| 0 | 983642909 | parking | - |
| 0 | 315254944 | parking | - |
| 0 | 315255260 | parking | - |
| 0 | 429538867 | parking | - |
| 0 | 429538869 | parking | - |
| 0 | 429538869 | parking | - |
| 0 | 429538870 | parking | - |
| 0 | 1292712925 | parking | - |
| 0 | 51474341 | parking | - |
| 0 | 51474349 | parking | - |
| 0 | 130329220 | parking | - |
| 0 | 550440371 | parking | - |
| 0 | 550440372 | parking | - |
| 0 | 550922554 | parking | - |
| 0 | 550922556 | parking | - |
| 0 | 550922557 | parking | - |
| 0 | 550922557 | parking | - |
| 0 | 578604282 | parking | - |
| 0 | 653764942 | parking | - |
| 0 | 681869340 | parking | - |
| 0 | 681869340 | parking | - |
| 0 | 681869344 | parking | - |
| 0 | 684640612 | parking | - |
| 0 | 684640612 | parking | - |
| 0 | 687215340 | parking | - |
| 0 | 701335463 | parking | - |
| 0 | 740990650 | parking | - |
| 0 | 743693687 | parking | - |
| 0 | 743693736 | parking | - |
| 0 | 751967929 | parking | - |
| 0 | 76422217 | parking | - |
| 11307731552 | 1220303880 | parking | - |
| 11523835360 | 684640612 | parking | - |
| 11523956047 | 1240344419 | parking | - |
| 11524028638 | 1240351308 | parking | - |
| 11558448521 | 1243599683 | parking | - |
| 11772812522 | 1267597726 | parking | - |
| 11772812555 | 1267597736 | parking | - |
| 11772812556 | 1267597736 | parking | - |
| 11897533961 | 51474341 | parking | - |
| 11959425874 | 1289773441 | parking | - |
| 12012242737 | 1296341542 | parking | - |
| 12030595314 | 1298716787 | parking | - |
| 12060558486 | 1302182906 | parking | - |
| 12060558488 | 1302182907 | parking | - |
| 12060558491 | 1302182908 | parking | - |
| 12063556353 | 1302550817 | parking | - |
| 12358240466 | 1335967350 | parking | - |
| 14264060454 | 1566461251 | parking | - |
| 1435781026 | 130329220 | parking | - |
| 1435817825 | 584934574 | parking | - |
| 1646537878 | 540332455 | parking | - |
| 1823286040 | 171269776 | parking | - |
| 2364890127 | 734921204 | parking | - |
| 2367930646 | 228160491 | parking | - |
| 2467072257 | 674710122 | parking | - |
| 2488863931 | 241187708 | parking | - |
| 2558980056 | 249265145 | parking | - |
| 2637193864 | 258354267 | parking | - |
| 305551784 | 733744917 | parking | - |
| 3097860266 | 506807336 | parking | - |
| 3189647834 | 313041111 | parking | - |
| 3189650110 | 313041392 | parking | - |
| 3213610820 | 315255260 | parking | - |
| 3213616335 | 541997482 | parking | - |
| 3672560430 | 363045450 | parking | - |
| 3756580158 | 372123721 | parking | - |
| 3756580187 | 372123714 | parking | - |
| 3756580188 | 372123715 | parking | - |
| 3756580195 | 372123709 | parking | - |
| 4919986747 | 1289773444 | parking | - |
| 4919986766 | 501100193 | parking | - |
| 4964621082 | 506806776 | parking | - |
| 5057581574 | 518488253 | parking | - |
| 5310382178 | 549750516 | parking | - |
| 5310382180 | 1030830618 | parking | - |
| 5313032321 | 550037860 | parking | - |
| 5332466432 | 81047578 | parking | - |
| 5587082265 | 584484234 | parking | - |
| 5590646582 | 130332629 | parking | - |
| 5590646583 | 584934569 | parking | - |
| 5590646587 | 584934571 | parking | - |
| 5593412595 | 743693683 | parking | - |
| 5703165001 | 599459303 | parking | - |
| 5819570811 | 615419320 | parking | - |
| 5819578276 | 615420261 | parking | - |
| 5819578278 | 615420261 | parking | - |
| 5951736408 | 630270703 | parking | - |
| 6020505517 | 797191329 | parking | - |
| 6020505526 | 638848926 | parking | - |
| 6020505566 | 638848944 | parking | - |
| 6020505581 | 638848950 | parking | - |
| 6139514905 | 655259548 | parking | - |
| 6139514908 | 655259549 | parking | - |
| 6294630125 | 672189305 | parking | - |
| 6294774198 | 672204732 | parking | - |
| 6294774209 | 672204735 | parking | - |
| 6313560820 | 674164497 | parking | - |
| 6317355002 | 674571678 | parking | - |
| 6317355015 | 674571680 | parking | - |
| 6317355017 | 674571681 | parking | - |
| 6317355021 | 674571682 | parking | - |
| 6317355032 | 674571685 | parking | - |
| 6317355033 | 674571685 | parking | - |
| 6343074931 | 677430678 | parking | - |
| 6343074942 | 677430681 | parking | - |
| 6343074943 | 677430682 | parking | - |
| 6369493914 | 752885726 | parking | - |
| 6372551773 | 680574383 | parking | - |
| 6372551775 | 680574384 | parking | - |
| 6372923847 | 305187090 | parking | - |
| 6385667716 | 681869336 | parking | - |
| 6385667717 | 681869337 | parking | - |
| 6385667719 | 681869338 | parking | - |
| 6385667737 | 681869342 | parking | - |
| 6385667742 | 681869344 | parking | - |
| 6385667764 | 681869348 | parking | - |
| 6385667769 | 681869350 | parking | - |
| 6428409594 | 685876067 | parking | - |
| 6441408598 | 687215340 | parking | - |
| 6466013550 | 689259830 | parking | - |
| 6466013553 | 689259831 | parking | - |
| 6466013559 | 689259833 | parking | - |
| 6466013568 | 689259836 | parking | - |
| 6466013570 | 689259837 | parking | - |
| 6466013886 | 689259840 | parking | - |
| 6466013887 | 689259841 | parking | - |
| 6466013929 | 689259849 | parking | - |
| 6466013932 | 689259851 | parking | - |
| 6478525533 | 672189302 | parking | - |
| 6507088957 | 693095782 | parking | - |
| 6507088961 | 693095783 | parking | - |
| 6507088964 | 693095784 | parking | - |
| 6507088966 | 693095785 | parking | - |
| 6507147506 | 693095793 | parking | - |
| 6507147510 | 693095794 | parking | - |
| 6507147524 | 693095797 | parking | - |
| 6507147553 | 701974720 | parking | - |
| 6507147556 | 693095805 | parking | - |
| 6521585629 | 694535214 | parking | - |
| 6542445039 | 696677948 | parking | - |
| 6549435472 | 697342798 | parking | - |
| 6549435479 | 697342799 | parking | - |
| 6549435482 | 697342800 | parking | - |
| 6549448302 | 708533545 | parking | - |
| 6549448315 | 697342810 | parking | - |
| 6549448320 | 697342811 | parking | - |
| 6553744374 | 697843200 | parking | - |
| 6568146780 | 699457055 | parking | - |
| 6568146784 | 699457056 | parking | - |
| 6708216673 | 713458437 | parking | - |
| 6721912796 | 715181425 | parking | - |
| 6742331617 | 717906661 | parking | - |
| 6742331627 | 717906664 | parking | - |
| 6743277025 | 718028029 | parking | - |
| 6743277027 | 718028030 | parking | - |
| 6743277028 | 718028030 | parking | - |
| 6743277031 | 718028032 | parking | - |
| 6743277033 | 718028033 | parking | - |
| 6743277035 | 718028034 | parking | - |
| 6744522348 | 718190047 | parking | - |
| 6744522351 | 718190048 | parking | - |
| 6744522354 | 718190049 | parking | - |
| 6744522357 | 718190050 | parking | - |
| 6744580032 | 718188467 | parking | - |
| 6744580035 | 718188468 | parking | - |
| 6744580038 | 718188469 | parking | - |
| 6744580041 | 718188470 | parking | - |
| 6744580044 | 718188471 | parking | - |
| 6744586304 | 718189449 | parking | - |
| 6744586308 | 718189450 | parking | - |
| 6744586311 | 718189451 | parking | - |
| 6744586314 | 718189452 | parking | - |
| 6765279498 | 721041471 | parking | - |
| 6765279505 | 721041473 | parking | - |
| 6883099643 | 734921204 | parking | - |
| 6936173766 | 740864632 | parking | - |
| 6936173768 | 740864633 | parking | - |
| 6936173780 | 740864637 | parking | - |
| 6936181618 | 740864650 | parking | - |
| 6937370267 | 740990648 | parking | - |
| 6937370270 | 740990649 | parking | - |
| 6937370273 | 740990650 | parking | - |
| 6937387209 | 740990662 | parking | - |
| 6937387212 | 740990663 | parking | - |
| 6937387215 | 740990664 | parking | - |
| 6937387221 | 740990666 | parking | - |
| 6937387224 | 740990667 | parking | - |
| 6937387227 | 740990668 | parking | - |
| 6937387230 | 740990669 | parking | - |
| 6937387232 | 740990670 | parking | - |
| 6937387234 | 740990671 | parking | - |
| 6937387238 | 740990672 | parking | - |
| 6937387240 | 740990673 | parking | - |
| 6937387243 | 740990674 | parking | - |
| 6937387246 | 740990675 | parking | - |
| 6937387249 | 740990676 | parking | - |
| 6937387251 | 740990677 | parking | - |
| 6937387254 | 740990678 | parking | - |
| 6937387257 | 740990679 | parking | - |
| 6937387266 | 740990681 | parking | - |
| 6937387269 | 740990682 | parking | - |
| 6937387272 | 740990683 | parking | - |
| 6937387275 | 740990684 | parking | - |
| 6937387277 | 740990685 | parking | - |
| 6937387279 | 740990686 | parking | - |
| 6937387282 | 740990687 | parking | - |
| 6937387285 | 740990688 | parking | - |
| 6937387288 | 740990689 | parking | - |
| 6937387291 | 740990690 | parking | - |
| 6937387295 | 740990691 | parking | - |
| 6937387296 | 740990692 | parking | - |
| 6937387300 | 740990693 | parking | - |
| 6937387303 | 740990694 | parking | - |
| 6937387306 | 740990695 | parking | - |
| 6937387309 | 740990696 | parking | - |
| 6937387320 | 740990699 | parking | - |
| 6937387323 | 740990700 | parking | - |
| 6937387326 | 740990701 | parking | - |
| 6937387336 | 740990703 | parking | - |
| 6937387339 | 740990704 | parking | - |
| 6937387342 | 740990705 | parking | - |
| 6937387345 | 740990706 | parking | - |
| 6937387348 | 740990707 | parking | - |
| 6937387351 | 740990708 | parking | - |
| 6937387354 | 740990709 | parking | - |
| 6937387357 | 740990710 | parking | - |
| 6937387360 | 740990711 | parking | - |
| 6937387364 | 740990712 | parking | - |
| 6937387366 | 740990713 | parking | - |
| 6937387369 | 740990714 | parking | - |
| 6937387373 | 740990715 | parking | - |
| 6938607945 | 741148540 | parking | - |
| 6938607948 | 741148541 | parking | - |
| 6938607951 | 741148542 | parking | - |
| 6938607961 | 741148546 | parking | - |
| 6938607984 | 741148553 | parking | - |
| 6938607987 | 741148554 | parking | - |
| 6938607989 | 741148555 | parking | - |
| 6938607992 | 741148556 | parking | - |
| 6938607995 | 741148557 | parking | - |
| 6938607998 | 741148558 | parking | - |
| 6938608000 | 741148559 | parking | - |
| 6938608001 | 741148560 | parking | - |
| 6938608003 | 741148561 | parking | - |
| 6938608009 | 741148562 | parking | - |
| 6938608011 | 741148563 | parking | - |
| 6938608015 | 741148564 | parking | - |
| 6938608032 | 741148566 | parking | - |
| 6938608033 | 741148567 | parking | - |
| 6938608035 | 741148568 | parking | - |
| 6938608037 | 741148569 | parking | - |
| 6938608040 | 741148570 | parking | - |
| 6938608044 | 741148571 | parking | - |
| 6938608047 | 741148572 | parking | - |
| 6938608051 | 741148573 | parking | - |
| 6938608054 | 741148574 | parking | - |
| 6938608060 | 741148576 | parking | - |
| 6938608065 | 741148577 | parking | - |
| 6938608067 | 741148578 | parking | - |
| 6938608070 | 741148579 | parking | - |
| 6938608073 | 741148580 | parking | - |
| 6938608140 | 741148611 | parking | - |
| 6938608143 | 741148612 | parking | - |
| 6938608146 | 741148613 | parking | - |
| 6950040670 | 742368910 | parking | - |
| 6950040674 | 742368911 | parking | - |
| 6960377655 | 743682943 | parking | - |
| 6960377658 | 743682944 | parking | - |
| 6960377661 | 743682945 | parking | - |
| 6960377668 | 743682947 | parking | - |
| 6960377671 | 743682948 | parking | - |
| 6960377674 | 743682949 | parking | - |
| 6960377677 | 743682950 | parking | - |
| 6960377680 | 743682951 | parking | - |
| 6960377683 | 743682952 | parking | - |
| 6960406086 | 743682953 | parking | - |
| 6960406089 | 743682954 | parking | - |
| 6960406092 | 743682955 | parking | - |
| 6960406095 | 743682956 | parking | - |
| 6960406109 | 743682959 | parking | - |
| 6960406112 | 743682960 | parking | - |
| 6960406116 | 743682963 | parking | - |
| 6960406119 | 743682964 | parking | - |
| 6960406122 | 743682965 | parking | - |
| 6960406125 | 743682966 | parking | - |
| 6960406128 | 743682967 | parking | - |
| 6960406131 | 743682968 | parking | - |
| 6960406134 | 743682969 | parking | - |
| 6960505495 | 743693684 | parking | - |
| 6960505521 | 743693687 | parking | - |
| 6960505523 | 743693688 | parking | - |
| 6960505631 | 743693729 | parking | - |
| 6960505634 | 743693730 | parking | - |
| 6960505637 | 743693731 | parking | - |
| 6960505640 | 743693732 | parking | - |
| 6960505643 | 743693733 | parking | - |
| 6960505646 | 743693734 | parking | - |
| 6960505649 | 743693735 | parking | - |
| 6960505668 | 743693741 | parking | - |
| 6960505672 | 743693742 | parking | - |
| 6960505674 | 743693743 | parking | - |
| 6960505677 | 743693744 | parking | - |
| 6960505680 | 743693745 | parking | - |
| 6960505683 | 743693746 | parking | - |
| 6960505686 | 743693747 | parking | - |
| 6960505701 | 743693750 | parking | - |
| 6960505704 | 743693751 | parking | - |
| 6960505705 | 743693752 | parking | - |
| 6960505708 | 743693753 | parking | - |
| 6960505712 | 743693754 | parking | - |
| 6960505715 | 743693755 | parking | - |
| 6960505725 | 743693758 | parking | - |
| 6960505728 | 743693759 | parking | - |
| 6960505731 | 743693760 | parking | - |
| 6960505734 | 743693761 | parking | - |
| 6960505736 | 743693762 | parking | - |
| 6960505738 | 743693763 | parking | - |
| 6960505741 | 743693764 | parking | - |
| 6960505744 | 743693765 | parking | - |
| 6960505750 | 743693767 | parking | - |
| 6960505753 | 743693768 | parking | - |
| 6960505756 | 743693769 | parking | - |
| 6960505759 | 743693770 | parking | - |
| 6960505762 | 743693771 | parking | - |
| 6960505765 | 743693772 | parking | - |
| 6960505768 | 743693773 | parking | - |
| 6960505771 | 743693774 | parking | - |
| 6960505774 | 743693775 | parking | - |
| 6960505780 | 743693776 | parking | - |
| 6960505783 | 743693777 | parking | - |
| 6960505786 | 743693778 | parking | - |
| 6960505789 | 743693779 | parking | - |
| 6960505792 | 743693780 | parking | - |
| 6960505795 | 743693781 | parking | - |
| 6960505798 | 743693782 | parking | - |
| 6960505801 | 743693783 | parking | - |
| 7024027199 | 751360125 | parking | - |
| 7027790322 | 751780015 | parking | - |
| 7027790325 | 751780016 | parking | - |
| 7027790328 | 751780017 | parking | - |
| 7027790331 | 751780018 | parking | - |
| 7027790334 | 751780019 | parking | - |
| 7027790337 | 751780020 | parking | - |
| 7027790340 | 751780021 | parking | - |
| 7027790344 | 751780022 | parking | - |
| 7027790347 | 751780023 | parking | - |
| 7027790350 | 751780024 | parking | - |
| 7027790353 | 751780025 | parking | - |
| 7027790366 | 751780027 | parking | - |
| 7027790369 | 751780028 | parking | - |
| 7027790372 | 751780029 | parking | - |
| 7027790375 | 751780030 | parking | - |
| 7027790378 | 751780031 | parking | - |
| 7027790381 | 751780032 | parking | - |
| 7027790384 | 751780033 | parking | - |
| 7027802087 | 751780034 | parking | - |
| 7027802090 | 751780035 | parking | - |
| 7027802093 | 751780036 | parking | - |
| 7027802096 | 751780037 | parking | - |
| 7027802099 | 751780038 | parking | - |
| 7027802102 | 751780039 | parking | - |
| 7027802105 | 751780040 | parking | - |
| 7027802108 | 751780041 | parking | - |
| 7027802111 | 751780042 | parking | - |
| 7027802114 | 751780043 | parking | - |
| 7027802117 | 751780044 | parking | - |
| 7027802120 | 751780045 | parking | - |
| 7027802123 | 751780046 | parking | - |
| 7027802126 | 751780047 | parking | - |
| 7027802129 | 751780048 | parking | - |
| 7027802132 | 751780049 | parking | - |
| 7027802135 | 751780050 | parking | - |
| 7027802138 | 751780051 | parking | - |
| 7027802141 | 751780052 | parking | - |
| 7027802144 | 751780053 | parking | - |
| 7027802146 | 751780054 | parking | - |
| 7027802149 | 751780055 | parking | - |
| 7027802152 | 751780056 | parking | - |
| 7027802155 | 751780057 | parking | - |
| 7027802158 | 751780058 | parking | - |
| 7027802161 | 751780059 | parking | - |
| 7027802164 | 751780060 | parking | - |
| 7027802166 | 751780061 | parking | - |
| 7027802169 | 751780062 | parking | - |
| 7027802172 | 751780063 | parking | - |
| 7027802175 | 751780064 | parking | - |
| 7027802178 | 751780065 | parking | - |
| 7027802181 | 751780066 | parking | - |
| 7027802184 | 751780067 | parking | - |
| 7027802187 | 751780068 | parking | - |
| 7027802190 | 751780069 | parking | - |
| 7027802193 | 751780070 | parking | - |
| 7027802196 | 751780071 | parking | - |
| 7027802199 | 751780072 | parking | - |
| 7027802202 | 751780073 | parking | - |
| 7027802205 | 751780074 | parking | - |
| 7027802208 | 751780075 | parking | - |
| 7027802211 | 751780076 | parking | - |
| 7027802214 | 751780077 | parking | - |
| 7027802217 | 751780078 | parking | - |
| 7027802220 | 751780079 | parking | - |
| 7027802223 | 751780080 | parking | - |
| 7027802226 | 751780081 | parking | - |
| 7027802227 | 751780083 | parking | - |
| 7027802230 | 751780082 | parking | - |
| 7027802239 | 751780084 | parking | - |
| 7027802242 | 751780085 | parking | - |
| 7027802245 | 751780086 | parking | - |
| 7027802248 | 751780087 | parking | - |
| 7027802251 | 751780088 | parking | - |
| 7027802254 | 751780089 | parking | - |
| 7027802257 | 751780090 | parking | - |
| 7027802260 | 751780091 | parking | - |
| 7027802263 | 751780092 | parking | - |
| 7027802266 | 751780093 | parking | - |
| 7027802269 | 751780094 | parking | - |
| 7027802272 | 751780095 | parking | - |
| 7027802274 | 751780096 | parking | - |
| 7027802277 | 751780097 | parking | - |
| 7027802280 | 751780098 | parking | - |
| 7027802283 | 751780099 | parking | - |
| 7027802286 | 751780100 | parking | - |
| 7027802289 | 751780101 | parking | - |
| 7027802292 | 751780102 | parking | - |
| 7027802295 | 751780103 | parking | - |
| 7027802298 | 751780104 | parking | - |
| 7027802301 | 751780105 | parking | - |
| 7027802304 | 751780106 | parking | - |
| 7027802307 | 751780107 | parking | - |
| 7027802310 | 751780108 | parking | - |
| 7027802313 | 751780109 | parking | - |
| 7027802316 | 751780110 | parking | - |
| 7027802319 | 751780111 | parking | - |
| 7027802322 | 751780112 | parking | - |
| 7027802325 | 751780113 | parking | - |
| 7027802328 | 751780114 | parking | - |
| 7027802331 | 751780115 | parking | - |
| 7027802334 | 751780116 | parking | - |
| 7027802337 | 751780117 | parking | - |
| 7027802340 | 751780118 | parking | - |
| 7027802352 | 751780120 | parking | - |
| 7027802355 | 751780121 | parking | - |
| 7027802358 | 751780122 | parking | - |
| 7027802361 | 751780123 | parking | - |
| 7027802364 | 751780124 | parking | - |
| 7027802367 | 751780125 | parking | - |
| 7027802370 | 751780126 | parking | - |
| 7027802373 | 751780127 | parking | - |
| 7027802376 | 751780128 | parking | - |
| 7027802379 | 751780129 | parking | - |
| 7027802382 | 751780130 | parking | - |
| 7027802385 | 751780131 | parking | - |
| 7027802388 | 751780132 | parking | - |
| 7027802391 | 751780133 | parking | - |
| 7027802394 | 751780134 | parking | - |
| 7027802397 | 751780135 | parking | - |
| 7027802400 | 751780136 | parking | - |
| 7027802403 | 751780137 | parking | - |
| 7027802406 | 751780138 | parking | - |
| 7027802409 | 751780139 | parking | - |
| 7027802412 | 751780140 | parking | - |
| 7027802415 | 751780141 | parking | - |
| 7027802418 | 751780142 | parking | - |
| 7027802421 | 751780143 | parking | - |
| 7027802424 | 751780144 | parking | - |
| 7027802427 | 751780145 | parking | - |
| 7027802430 | 751780146 | parking | - |
| 7027802433 | 751780147 | parking | - |
| 7027802436 | 751780148 | parking | - |
| 7027802439 | 751780149 | parking | - |
| 7027802442 | 751780150 | parking | - |
| 7027802445 | 751780151 | parking | - |
| 7027802448 | 751780152 | parking | - |
| 7029411173 | 751967920 | parking | - |
| 7029411177 | 751967921 | parking | - |
| 7029411180 | 751967922 | parking | - |
| 7029411183 | 751967923 | parking | - |
| 7029411186 | 751967924 | parking | - |
| 7029411189 | 751967925 | parking | - |
| 7029411192 | 751967926 | parking | - |
| 7029411195 | 751967927 | parking | - |
| 7029411198 | 751967928 | parking | - |
| 7029411200 | 751967929 | parking | - |
| 7029411247 | 751967945 | parking | - |
| 7029411250 | 751967946 | parking | - |
| 7029411253 | 751967947 | parking | - |
| 7029411256 | 751967948 | parking | - |
| 7029411259 | 751967949 | parking | - |
| 7029411262 | 751967950 | parking | - |
| 7029854163 | 752026256 | parking | - |
| 7034967529 | 615419347 | parking | - |
| 7034967530 | 752885725 | parking | - |
| 7076796678 | 757758221 | parking | - |
| 7076796679 | 757758221 | parking | - |
| 7081375549 | 758257130 | parking | - |
| 7081420395 | 758257140 | parking | - |
| 7129589717 | 762984084 | parking | - |
| 7129714663 | 763000306 | parking | - |
| 7142015223 | 764493658 | parking | - |
| 7142015226 | 764493659 | parking | - |
| 7142015229 | 764493660 | parking | - |
| 7142015232 | 764493661 | parking | - |
| 7142015237 | 764493662 | parking | - |
| 7142044495 | 764493728 | parking | - |
| 7175429652 | 768585978 | parking | - |
| 7204817599 | 771764578 | parking | - |
| 7204817616 | 771764581 | parking | - |
| 7323854274 | 784053174 | parking | - |
| 7340772419 | 785382149 | parking | - |
| 7357630290 | 787014976 | parking | - |
| 7527399012 | 804759033 | parking | - |
| 7527399024 | 804759037 | parking | - |
| 7527399027 | 804759038 | parking | - |
| 7527399030 | 804759039 | parking | - |
| 7527399033 | 804759040 | parking | - |
| 7527399036 | 804759041 | parking | - |
| 7527399039 | 804759042 | parking | - |
| 7527399042 | 804759043 | parking | - |
| 7527399045 | 804759044 | parking | - |
| 7527399048 | 804759045 | parking | - |
| 7527399051 | 804759046 | parking | - |
| 7527399066 | 804759053 | parking | - |
| 7527399069 | 804759054 | parking | - |
| 7527461592 | 804759063 | parking | - |
| 7527461596 | 804759064 | parking | - |
| 7527461621 | 804759066 | parking | - |
| 7527461625 | 804759067 | parking | - |
| 7576030295 | 810314622 | parking | - |
| 7576030298 | 810314622 | parking | - |
| 7576030318 | 810314626 | parking | - |
| 7632642668 | 817248583 | parking | - |
| 7773829079 | 832684684 | parking | - |
| 7814362273 | 837283911 | parking | - |
| 7814362279 | 837283912 | parking | - |
| 7841646519 | 840364590 | parking | - |
| 8253095606 | 887677037 | parking | - |
| 9043973574 | 977393931 | parking | - |
| 9094727032 | 983642909 | parking | - |
| 9690934357 | 1054564114 | parking | - |
| 9701258566 | 1055787697 | parking | - |
| 9959950618 | 1087034163 | parking | - |

## Ramp connectivity

Every *_link chain connects a major road at two or more points.

## One-way traps

No traps: every node inside the bbox can reach and be reached from the main network.

## Junction clusters

- 186 merged junctions; each road keeps its own line through them. Largest arm offsets from the centroid:
  - c7029411185 (OSM 7029411185, 7029411188, 7029411191, 7029411249, 7029411252, 7029411255, 7029411258): 25.375 m
  - c7027802250 (OSM 7027802250, 7027802253, 7027802256, 7027802259, 7027802262, 7027802265, 7027802268): 17.164 m
  - c13399166783 (OSM 901055626, 13399166783, 13399166786): 16.923 m
  - c6960505494 (OSM 901064142, 901065532, 6960505494, 6960505502): 16.855 m
  - c6549448308 (OSM 6549448308, 6549448311, 6549448313, 6549448317, 6742331622): 15.502 m
  - c7029411174 (OSM 7029411174, 7029411176, 7029411179, 7029411182, 7029411260): 14.934 m
  - c2450575866 (OSM 901065446, 2450575866, 6126700901): 12.593 m
  - c13968160765 (OSM 2638262437, 6466013565, 13968160765): 12.591 m
  - c7027790365 (OSM 7027790365, 7027790368, 7027790371, 7027790374, 7027790377, 7027790383): 12.323 m
  - c3097699221 (OSM 901056017, 3097699221, 3097699226): 11.528 m

## Water

- Polygons written: 11; relations or ways skipped: 0

## Barriers

- curb 1792, parapet 31, median 8, guardrail 10, soundwall 1, roadblock 127

## Retaining walls

- 23 walls, 700.1 m in all, the tallest 7.18 m (731 of 99966 edge stations)
- 3 tops lowered to the ground behind them (the fill was kept off another road's grading or a building)

## Buildings

- Footprints written: 6458; height from tag/levels/default: {'default': 5943, 'levels': 512, 'tag': 1}
- With an entrance: 6405; by source: {'osm': 42, 'house_hint': 5508, 'storefront': 181, 'street': 674, 'override': 0}
- Without an entrance: 53
- Reserved wall spans by kind: {'garage_portal': 3, 'entrance': 6405, 'storefront': 745}
- Overlapping spans trimmed or dropped (warning): 186
- Facade styles: brick_row 46, stone_heritage 8, apartment_block 167, office_glass 6, office_precast 220, institutional 41, industrial 193, house 5777
- Facade sources: tag 20, use 6359, place 52, override 0, default 27

## Elevation

- Road height range: 55.661 m to 88.819 m
- Bridge/tunnel (fixed) vertices: 57; approach vertices raised or lowered to meet them: 33
- Conflicting bridge constraints: 8; bridge chains without a ground anchor: 0
- Vertices under a bridge footprint refilled from neighbours (DTM keeps decks): 96
- Worst residual grade: 0.2154; edges still over their class limit: 7
  w1339260499.0, w76419639.0, w76419769.0, w76420311.0, w76420841.0, w76421329.0, w76422894.0
- Shared heights: 24 deck and 31 ground vertices; largest step before 0.69 m, left after 0.618 m
- Span chains raised again for clearance after sharing: 0
- Decks short of their clearance over a road: 0
- Bridges inferred from untagged crossings: 0
