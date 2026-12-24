# Prefix Pivot Sort (arXiv:2612.25605)

Aggregated 945 validated rows from 2 CSV file(s). Each row below is grouped by algorithm, distribution, n, and mode. Comparison and merge-span metrics are arithmetic means, timing metrics are medians, and memory bounds/peaks are maxima.

Build IDs: `prefix-2612`.

For random permutations, comparison excess is `100 * (mean comparisons - lg(n!)) / lg(n!)`; it is reported as `n/a` for other distributions. Timing metrics use only `time` rows, while comparison, heap, and merge metrics use only `count` rows.

## `dup16`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 537,659.3 | 5.376593 | 5.126990–5.815560 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 783,943.8 | 7.839438 | 7.837660–7.841680 | n/a | n/a | n/a | 377,448 | 3.774 | 0 | 10.310 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 563,465.8 | 5.634658 | 5.487150–5.788460 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 539,700.8 | 5.397008 | 5.310390–5.498370 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 1,503,097 | 15.030970 | 14.773960–15.173740 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 1,282,142 | 12.821 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 3,931,262 | 39.313 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 298,424 | 2.984 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 509,005 | 5.090 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 1,861,689 | 18.617 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

## `equal`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 200,024 | 2.000240 | 2.000240–2.000240 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 2,304 | 0.023 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 1,429,003 | 14.290030 | 14.290030–14.290030 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 90,826 | 0.908 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 29,294 | 0.293 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 29,535 | 0.295 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 30,427 | 0.304 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 599,594 | 5.996 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

## `nearly1`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 1,269,730.8 | 12.697308 | 12.650450–12.758020 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 267,620 | 2.676200 | 2.638210–2.707830 | n/a | n/a | n/a | 401,888 | 4.019 | 0 | 9.320 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 1,186,256.5 | 11.862565 | 11.801840–11.957390 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 528,832.5 | 5.288325 | 5.034050–5.513570 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 2,089,135 | 20.891350 | 20.119970–21.125510 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 478,928 | 4.789 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 722,405 | 7.224 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 508,433 | 5.084 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 871,997 | 8.720 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 752,201 | 7.522 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

## `organpipe`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 2,600,206 | 26.002060 | 26.002060–26.002060 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 199,998 | 1.999980 | 1.999980–1.999980 | n/a | n/a | n/a | 402,296 | 4.023 | 0 | 1.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 200,003 | 2.000030 | 2.000030–2.000030 | n/a | n/a | n/a | 399,992 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 223,900 | 2.239000 | 2.239000–2.239000 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 4,483,804 | 44.838040 | 44.838040–44.838040 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 1,805,076 | 18.051 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 110,122 | 1.101 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 127,047 | 1.270 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 163,838 | 1.638 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 5,027,953 | 50.280 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

## `random`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 1,860,686.8 | 18.606868 | 18.419660–18.719260 | 15.167042 | 3.439827 | +22.680% | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 1,528,837.2 | 15.288372 | 15.286920–15.291270 | 15.167042 | 0.121330 | +0.800% | 402,296 | 4.023 | 0 | 10.959 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 1,844,911.2 | 18.449112 | 18.225610–18.838470 | 15.167042 | 3.282070 | +21.639% | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 1,716,996.7 | 17.169967 | 17.100940–17.261830 | 15.167042 | 2.002925 | +13.206% | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 2,014,785.7 | 20.147857 | 19.615680–20.723830 | 15.167042 | 4.980815 | +32.840% | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 4,534,456 | 45.345 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 6,454,243 | 64.542 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 1,862,750 | 18.628 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 1,608,901 | 16.089 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 4,648,350 | 46.483 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

## `reversed`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 300,032 | 3.000320 | 3.000320–3.000320 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 2,304 | 0.023 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 100,000 | 1.000000 | 1.000000–1.000000 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 1,516,394 | 15.163940 | 15.163940–15.163940 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 82,803 | 0.828 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 38,198 | 0.382 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 38,381 | 0.384 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 38,235 | 0.382 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 457,680 | 4.577 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

## `runs1024`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 2,022,704.8 | 20.227048 | 20.032370–20.374760 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 769,105.3 | 7.691053 | 7.690730–7.691390 | n/a | n/a | n/a | 400,896 | 4.009 | 0 | 6.691 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 791,399 | 7.913990 | 7.910600–7.921570 | n/a | n/a | n/a | 537,856 | 5.379 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 1,715,520.3 | 17.155203 | 17.101570–17.205300 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 2,123,296.5 | 21.232965 | 20.585350–21.542300 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 2,878,267 | 28.783 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 2,422,305 | 24.223 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 2,552,163 | 25.522 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 1,634,303 | 16.343 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 3,108,635 | 31.086 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

## `sorted`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 200,010 | 2.000100 | 2.000100–2.000100 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 2,304 | 0.023 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 2,113,369 | 21.133690 | 21.133690–21.133690 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 55,226 | 0.552 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 27,643 | 0.276 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 26,780 | 0.268 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 26,459 | 0.265 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 605,064 | 6.051 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

## `tail10`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 6 | 1,863,428.7 | 18.634287 | 18.418260–19.117330 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 6 | 304,888.2 | 3.048882 | 2.973160–3.096920 | n/a | n/a | n/a | 74,616 | 0.746 | 0 | 1.772 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 6 | 335,583.5 | 3.355835 | 3.341550–3.374570 | n/a | n/a | n/a | 72,312 | 0.723 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 6 | 355,160.2 | 3.551602 | 3.524570–3.565480 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 6 | 2,423,871.5 | 24.238715 | 20.343150–35.368720 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `pdqsort_branchy` | 15 | 2,042,152 | 20.422 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `powersort` | 15 | 763,345 | 7.633 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `prefix_pivot` | 15 | 435,841 | 4.358 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `sotsort` | 15 | 373,344 | 3.733 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
| `std_sort` | 15 | 2,351,941 | 23.519 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`prefix-2612` |
