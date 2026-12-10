# SotSort stable bounded-buffer sorting (arXiv:2611.24786)

Aggregated 672 validated rows from 2 CSV file(s). Each row below is grouped by algorithm, distribution, n, and mode. Comparison and merge-span metrics are arithmetic means, timing metrics are medians, and memory bounds/peaks are maxima.

Build IDs: `sotsort-2611`.

For random permutations, comparison excess is `100 * (mean comparisons - lg(n!)) / lg(n!)`; it is reported as `n/a` for other distributions. Timing metrics use only `time` rows, while comparison, heap, and merge metrics use only `count` rows.

## `dup16`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `powersort` | 6 | 783,776.3 | 7.837763 | 7.832680–7.847770 | n/a | n/a | n/a | 377,520 | 3.775 | 0 | 10.311 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 6 | 537,553.5 | 5.375535 | 5.313210–5.437250 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 6 | 1,505,500.3 | 15.055003 | 14.754530–15.434590 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 6 | 1,566,320.8 | 15.663208 | 15.654820–15.673890 | n/a | n/a | n/a | 400,000 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `powersort` | 15 | 4,089,016 | 40.890 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 15 | 515,932 | 5.159 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 15 | 1,971,298 | 19.713 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 15 | 2,891,945 | 28.919 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

## `equal`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `powersort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 2,304 | 0.023 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 6 | 1,429,003 | 14.290030 | 14.290030–14.290030 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 6 | 879,918 | 8.799180 | 8.799180–8.799180 | n/a | n/a | n/a | 400,000 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `powersort` | 15 | 29,899 | 0.299 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 15 | 29,955 | 0.300 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 15 | 621,168 | 6.212 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 15 | 584,745 | 5.847 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

## `nearly1`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `powersort` | 6 | 268,635.7 | 2.686357 | 2.659480–2.707880 | n/a | n/a | n/a | 402,144 | 4.021 | 0 | 9.316 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 6 | 522,234.5 | 5.222345 | 5.055190–5.391290 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 6 | 2,089,802 | 20.898020 | 20.726280–20.998490 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 6 | 1,355,792.3 | 13.557923 | 13.483570–13.613300 | n/a | n/a | n/a | 400,000 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `powersort` | 15 | 728,562 | 7.286 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 15 | 875,733 | 8.757 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 15 | 762,945 | 7.629 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 15 | 845,557 | 8.456 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

## `organpipe`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `powersort` | 6 | 199,998 | 1.999980 | 1.999980–1.999980 | n/a | n/a | n/a | 402,296 | 4.023 | 0 | 1.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 6 | 223,900 | 2.239000 | 2.239000–2.239000 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 6 | 4,483,804 | 44.838040 | 44.838040–44.838040 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 6 | 871,476 | 8.714760 | 8.714760–8.714760 | n/a | n/a | n/a | 400,000 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `powersort` | 15 | 108,794 | 1.088 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 15 | 162,469 | 1.625 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 15 | 4,968,920 | 49.689 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 15 | 779,725 | 7.797 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

## `random`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `powersort` | 6 | 1,528,829.7 | 15.288297 | 15.285610–15.291620 | 15.167042 | 0.121255 | +0.799% | 402,296 | 4.023 | 0 | 10.959 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 6 | 1,716,149.7 | 17.161497 | 17.112510–17.203990 | 15.167042 | 1.994455 | +13.150% | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 6 | 1,999,100.3 | 19.991003 | 19.795740–20.146060 | 15.167042 | 4.823962 | +31.806% | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 6 | 1,595,196.2 | 15.951962 | 15.943980–15.957190 | 15.167042 | 0.784920 | +5.175% | 400,000 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `powersort` | 15 | 7,028,810 | 70.288 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 15 | 1,742,244 | 17.422 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 15 | 5,087,306 | 50.873 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 15 | 6,027,585 | 60.276 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

## `reversed`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `powersort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 2,304 | 0.023 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 6 | 100,000 | 1.000000 | 1.000000–1.000000 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 6 | 1,516,394 | 15.163940 | 15.163940–15.163940 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 6 | 763,036 | 7.630360 | 7.630360–7.630360 | n/a | n/a | n/a | 400,000 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `powersort` | 15 | 36,809 | 0.368 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 15 | 37,091 | 0.371 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 15 | 458,305 | 4.583 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 15 | 862,291 | 8.623 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

## `runs1024`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `powersort` | 6 | 769,089.7 | 7.690897 | 7.690560–7.691060 | n/a | n/a | n/a | 400,896 | 4.009 | 0 | 6.691 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 6 | 1,716,121.8 | 17.161218 | 17.108240–17.190110 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 6 | 2,133,431.2 | 21.334312 | 20.696800–21.966850 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 6 | 1,245,252 | 12.452520 | 12.452110–12.452790 | n/a | n/a | n/a | 400,000 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `powersort` | 15 | 2,519,009 | 25.190 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 15 | 1,688,053 | 16.881 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 15 | 3,327,643 | 33.276 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 15 | 2,828,875 | 28.289 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

## `sorted`, n=100,000

### Count

| Algorithm | Samples | Mean comparisons | Comps/n | Comps/n range | lg(n!)/n | Excess comps/n | Excess vs lg(n!) | Heap aux (B) | Heap aux/n (B/elem) | FJ stack bound (B) | Merge span/n | Configuration |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `powersort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 2,304 | 0.023 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 6 | 99,999 | 0.999990 | 0.999990–0.999990 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 6 | 2,113,369 | 21.133690 | 21.133690–21.133690 | n/a | n/a | n/a | 0 | 0.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 6 | 879,918 | 8.799180 | 8.799180–8.799180 | n/a | n/a | n/a | 400,000 | 4.000 | 0 | 0.000 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |

### Time

| Algorithm | Samples | Time (ns) | ns/element | FJ stack bound (B) | Configuration |
| --- | --- | --- | --- | --- | --- |
| `powersort` | 15 | 27,777 | 0.278 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `sotsort` | 15 | 26,786 | 0.268 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_sort` | 15 | 607,180 | 6.072 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
| `std_stable` | 15 | 518,959 | 5.190 | 0 | sm=96, fj-thresh=0, fj-max=2048, build=`sotsort-2611` |
