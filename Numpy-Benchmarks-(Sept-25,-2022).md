# Benchmark Machine
* CPU: 2.6 GHz 6-Core Intel Core i7
* OS: Linux 5.19.0-76051900-generic
* RAM: 16GB
* Python: 3.8.5 (patched with [`gh-60074: add new stable API function PyType_FromMetaclass`](https://github.com/python/cpython/pull/93012))
* HPy: 0.0.4+
* run `cd benchmarks; asv run --python=python3 -v -e` on the [`graal-team/hpy` branch](https://github.com/hpyproject/numpy-hpy/tree/graal-team/hpy)
# Results

| No. |Numpy CPython API (v1.22.1)|HPy CPython ABI|HPy Universal|Benchmarks|
| :-- |:--|:--|:--|:--|
| - |Baseline|0.25%|0.58%|_Average_|
| 1 |49.373`μs`|116.583`μs` `136.13%`|115.117`μs` `133.16%`|bench_ufunc_strides.AVX_UFunc_log.time_log(4, 'f')|
| 2 |481.552`μs`|1.108`ms` `130.05%`|1.086`ms` `125.55%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 1, 'f')|
| 3 |432.868`μs`|896.196`μs` `107.04%`|454.304`μs` `4.95%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 1, 'f')|
| 4 |33.423`μs`|68.582`μs` `105.20%`|34.541`μs` `3.35%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 2, 'F')|
| 5 |99.430`μs`|201.866`μs` `103.02%`|102.023`μs` `2.61%`|bench_lib.Nan.time_nanmax(200000, 0.1)|
| 6 |1.744`ms`|1.752`ms` `0.45%`|3.390`ms` `94.34%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 2, 'f')|
| 7 |102.229`μs`|197.718`μs` `93.41%`|109.683`μs` `7.29%`|bench_lib.Nan.time_nanmax(200000, 0)|
| 8 |34.088`μs`|65.925`μs` `93.40%`|34.519`μs` `1.26%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 4, 'F')|
| 9 |1.737`ms`|1.766`ms` `1.67%`|3.321`ms` `91.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 2, 'f')|
| 10 |1.726`ms`|1.740`ms` `0.82%`|3.257`ms` `88.68%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 1, 'f')|
| 11 |16.583`μs`|16.862`μs` `1.69%`|31.261`μs` `88.52%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 1, 'F')|
| 12 |1.119`ms`|1.194`ms` `6.74%`|2.101`ms` `87.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 4, 'd')|
| 13 |1.249`ms`|2.089`ms` `67.19%`|2.271`ms` `81.79%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 1, 'd')|
| 14 |14.002`μs`|25.266`μs` `80.45%`|23.577`μs` `68.39%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 1, 'F')|
| 15 |1.197`ms`|1.239`ms` `3.49%`|2.156`ms` `80.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 1, 'd')|
| 16 |1.400`ms`|2.507`ms` `79.04%`|2.481`ms` `77.15%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 2, 'f')|
| 17 |1.825`ms`|1.851`ms` `1.40%`|3.253`ms` `78.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 1, 'd')|
| 18 |1.731`ms`|1.745`ms` `0.85%`|3.051`ms` `76.29%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 2, 'f')|
| 19 |1.397`ms`|1.414`ms` `1.16%`|2.434`ms` `74.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 2, 'f')|
| 20 |1.722`ms`|1.745`ms` `1.35%`|2.995`ms` `73.91%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 2, 'f')|
| 21 |1.743`ms`|1.754`ms` `0.65%`|3.015`ms` `72.97%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 2, 'd')|
| 22 |1.290`ms`|1.296`ms` `0.45%`|2.223`ms` `72.33%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 4, 'd')|
| 23 |1.233`ms`|1.248`ms` `1.28%`|2.111`ms` `71.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 1, 'd')|
| 24 |1.428`ms`|1.431`ms` `0.26%`|2.434`ms` `70.50%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 4, 'f')|
| 25 |78.722`μs`|134.184`μs` `70.45%`|81.484`μs` `3.51%`|bench_ufunc_strides.AVX_UFunc_log.time_log(1, 'd')|
| 26 |3.483`ms`|5.935`ms` `70.37%`|3.556`ms` `2.08%`|bench_linalg.Linalg.time_op('svd', 'float64')|
| 27 |1.254`ms`|1.301`ms` `3.82%`|2.115`ms` `68.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 1, 'd')|
| 28 |14.511`μs`|24.368`μs` `67.93%`|14.726`μs` `1.48%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 2, 'F')|
| 29 |3.540`ms`|5.943`ms` `67.86%`|5.917`ms` `67.13%`|bench_linalg.Linalg.time_op('svd', 'int32')|
| 30 |14.780`μs`|24.651`μs` `66.79%`|15.082`μs` `2.04%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 1, 'D')|
| 31 |2.169`ms`|2.181`ms` `0.55%`|3.614`ms` `66.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 2, 'f')|
| 32 |1.310`ms`|1.313`ms` `0.19%`|2.181`ms` `66.50%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 2, 'd')|
| 33 |79.869`μs`|132.150`μs` `65.46%`|132.826`μs` `66.31%`|bench_ufunc_strides.AVX_UFunc_log.time_log(2, 'd')|
| 34 |80.255`μs`|131.389`μs` `63.71%`|132.940`μs` `65.65%`|bench_ufunc_strides.AVX_UFunc_log.time_log(4, 'd')|
| 35 |3.580`ms`|5.927`ms` `65.55%`|3.611`ms` `0.87%`|bench_linalg.Linalg.time_op('svd', 'float32')|
| 36 |1.298`ms`|2.141`ms` `64.90%`|2.088`ms` `60.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 2, 'd')|
| 37 |7.595`ms`|12.459`ms` `64.04%`|7.780`ms` `2.43%`|bench_linalg.Linalg.time_op('svd', 'complex128')|
| 38 |4.580`ms`|7.473`ms` `63.16%`|4.592`ms` `0.25%`|bench_linalg.Linalg.time_op('pinv', 'float64')|
| 39 |2.258`ms`|2.260`ms` `0.10%`|3.597`ms` `59.31%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 4, 'f')|
| 40 |1.405`ms`|2.233`ms` `58.90%`|2.219`ms` `57.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 4, 'd')|
| 41 |9.154`ms`|14.449`ms` `57.85%`|9.260`ms` `1.16%`|bench_linalg.Linalg.time_op('pinv', 'complex64')|
| 42 |4.587`ms`|7.223`ms` `57.45%`|4.638`ms` `1.10%`|bench_linalg.Linalg.time_op('pinv', 'int64')|
| 43 |7.684`ms`|12.097`ms` `57.44%`|7.850`ms` `2.16%`|bench_linalg.Linalg.time_op('svd', 'complex64')|
| 44 |4.619`ms`|7.178`ms` `55.38%`|4.641`ms` `0.46%`|bench_linalg.Linalg.time_op('pinv', 'int16')|
| 45 |4.629`ms`|7.177`ms` `55.05%`|4.651`ms` `0.48%`|bench_linalg.Linalg.time_op('pinv', 'int32')|
| 46 |30.418`ms`|46.457`ms` `52.73%`|30.799`ms` `1.25%`|bench_linalg.Eindot.time_einsum_ijk_jil_kl|
| 47 |262.069`μs`|392.829`μs` `49.90%`|273.315`μs` `4.29%`|bench_linalg.Linalg.time_op('det', 'int32')|
| 48 |2.082`ms`|3.062`ms` `47.04%`|2.109`ms` `1.28%`|bench_random.RNG.time_normal_zig('numpy')|
| 49 |2.391`ms`|3.500`ms` `46.40%`|2.400`ms` `0.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 1, 'd')|
| 50 |7.029`μs`|10.230`μs` `45.55%`|10.007`μs` `42.38%`|bench_core.CorrConv.time_correlate(1000, 10, 'full')|
| 51 |268.322`μs`|388.572`μs` `44.82%`|272.921`μs` `1.71%`|bench_linalg.Linalg.time_op('det', 'int16')|
| 52 |6.900`μs`|9.989`μs` `44.76%`|9.876`μs` `43.12%`|bench_core.CorrConv.time_correlate(1000, 10, 'same')|
| 53 |264.151`μs`|382.304`μs` `44.73%`|277.097`μs` `4.90%`|bench_linalg.Linalg.time_op('det', 'float32')|
| 54 |91.245`μs`|92.737`μs` `1.64%`|113.531`μs` `24.42%`|bench_core.CorrConv.time_correlate(1000, 100, 'same')|
| 55 |84.424`μs`|104.863`μs` `24.21%`|104.569`μs` `23.86%`|bench_core.CorrConv.time_correlate(1000, 100, 'valid')|
| 56 |7.917`ms`|7.957`ms` `0.51%`|9.794`ms` `23.71%`|bench_ufunc.UFunc.time_ufunc_types('tan')|
| 57 |170.892`μs`|174.573`μs` `2.15%`|210.568`μs` `23.22%`|bench_linalg.Einsum.time_einsum_contig_contig(<class 'numpy.float64'>)|
| 58 |22.233`μs`|22.652`μs` `1.89%`|27.216`μs` `22.42%`|bench_lib.Nan.time_nanmax(200, 0)|
| 59 |10.139`μs`|12.361`μs` `21.92%`|10.271`μs` `1.31%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 1, 'F')|
| 60 |61.609`μs`|75.062`μs` `21.84%`|63.828`μs` `3.60%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 1, 'd')|
| 61 |237.254`μs`|238.202`μs` `0.40%`|287.900`μs` `21.35%`|bench_random.Randint_dtype.time_randint_fast('uint16')|
| 62 |89.283`μs`|91.519`μs` `2.50%`|107.870`μs` `20.82%`|bench_linalg.Einsum.time_einsum_contig_outstride0(<class 'numpy.float32'>)|
| 63 |14.201`μs`|16.950`μs` `19.36%`|16.687`μs` `17.51%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 1, 'D')|
| 64 |12.320`μs`|13.725`μs` `11.41%`|14.695`μs` `19.27%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 2, 'F')|
| 65 |10.455`μs`|12.183`μs` `16.53%`|12.417`μs` `18.77%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 1, 'F')|
| 66 |338.863`μs`|399.918`μs` `18.02%`|357.176`μs` `5.40%`|bench_function_base.Bincount.time_bincount|
| 67 |7.225`μs`|8.524`μs` `17.97%`|7.465`μs` `3.32%`|bench_scalar.ScalarMath.time_addition_pyint('complex256')|
| 68 |2.369`μs`|2.780`μs` `17.33%`|2.402`μs` `1.41%`|bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), out=array(3.)))|
| 69 |206.414`μs`|212.302`μs` `2.85%`|241.886`μs` `17.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 4, 'd')|
| 70 |12.397`μs`|14.464`μs` `16.67%`|13.576`μs` `9.51%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 2, 'F')|
| 71 |7.779`ms`|9.056`ms` `16.42%`|8.113`ms` `4.30%`|bench_core.VarComplex.time_var(1000000)|
| 72 |56.871`μs`|66.017`μs` `16.08%`|63.351`μs` `11.40%`|bench_linalg.Einsum.time_einsum_noncon_mul(<class 'numpy.float64'>)|
| 73 |1.261`ms`|1.274`ms` `1.04%`|1.463`ms` `16.01%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 4, 'f')|
| 74 |104.926`μs`|105.913`μs` `0.94%`|121.629`μs` `15.92%`|bench_linalg.Einsum.time_einsum_contig_contig(<class 'numpy.float32'>)|
| 75 |266.095`μs`|306.898`μs` `15.33%`|266.349`μs` `0.10%`|bench_linalg.Eindot.time_dot_d_dot_b_c|
| 76 |15.310`μs`|15.431`μs` `0.79%`|17.652`μs` `15.29%`|bench_function_base.Sort.time_sort('merge', 'int64', ('reversed',))|
| 77 |2.076`ms`|2.121`ms` `2.14%`|2.384`ms` `14.83%`|bench_lib.Nan.time_nanvar(200000, 2.0)|
| 78 |10.247`ms`|10.315`ms` `0.66%`|11.716`ms` `14.33%`|bench_core.CorrConv.time_correlate(1000, 10000, 'full')|
| 79 |108.794`μs`|123.764`μs` `13.76%`|111.477`μs` `2.47%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 4, 'd')|
| 80 |324.050`μs`|329.459`μs` `1.67%`|367.246`μs` `13.33%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint64'>, 95])|
| 81 |3.592`μs`|4.067`μs` `13.25%`|3.849`μs` `7.16%`|bench_ma.Indexing.time_scalar(True, 2, 100)|
| 82 |17.632`μs`|18.087`μs` `2.59%`|19.887`μs` `12.79%`|bench_ma.MA.time_masked_array|
| 83 |102.427`ms`|103.095`ms` `0.65%`|115.202`ms` `12.47%`|bench_core.CorrConv.time_convolve(100000, 1000, 'valid')|
| 84 |39.354`ms`|41.173`ms` `4.62%`|44.149`ms` `12.18%`|bench_linalg.Eindot.time_matmul_a_b|
| 85 |50.601`μs`|50.835`μs` `0.46%`|56.544`μs` `11.75%`|bench_core.CorrConv.time_convolve(50, 1000, 'same')|
| 86 |1.294`ms`|1.306`ms` `0.95%`|1.446`ms` `11.72%`|bench_random.RNG.time_normal_zig('Philox')|
| 87 |3.447`μs`|3.736`μs` `8.38%`|3.847`μs` `11.61%`|bench_ma.Indexing.time_scalar(True, 1, 10)|
| 88 |326.829`μs`|364.468`μs` `11.52%`|346.907`μs` `6.14%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint32'>, 1535])|
| 89 |1.490`ms`|1.545`ms` `3.66%`|1.660`ms` `11.40%`|bench_random.Randint_dtype.time_randint_slow('uint32')|
| 90 |19.749`μs`|20.220`μs` `2.38%`|21.983`μs` `11.31%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'numpy.int64'>)|
| 91 |62.982`μs`|70.061`μs` `11.24%`|63.249`μs` `0.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 2, 'd')|
| 92 |487.077`μs`|487.391`μs` `0.06%`|541.330`μs` `11.14%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'int64')|
| 93 |989.973`μs`|1.012`ms` `2.24%`|1.097`ms` `10.80%`|bench_random.Randint_dtype.time_randint_slow('uint8')|
| 94 |255.971`μs`|283.527`μs` `10.77%`|278.810`μs` `8.92%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint16'>, 2047])|
| 95 |316.298`μs`|329.852`μs` `4.29%`|350.003`μs` `10.66%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint32'>, 2047])|
| 96 |608.717`μs`|615.153`μs` `1.06%`|671.653`μs` `10.34%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint16'>, 1535])|
| 97 |51.333`μs`|56.588`μs` `10.24%`|51.761`μs` `0.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 1, 'd')|
| 98 |51.202`μs`|56.433`μs` `10.22%`|55.684`μs` `8.76%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 1, 'f')|
| 99 |3.621`μs`|3.990`μs` `10.20%`|3.834`μs` `5.88%`|bench_ma.Indexing.time_scalar(True, 2, 1000)|
| 100 |1.055`μs`|1.071`μs` `1.53%`|1.161`μs` `9.99%`|bench_scalar.ScalarMath.time_abs('longfloat')|
| 101 |3.635`μs`|3.987`μs` `9.67%`|3.673`μs` `1.04%`|bench_ma.Indexing.time_scalar(True, 2, 10)|
| 102 |272.428`μs`|274.465`μs` `0.75%`|298.449`μs` `9.55%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint16'>, 2047])|
| 103 |732.728`μs`|749.186`μs` `2.25%`|802.436`μs` `9.51%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint32'>, 1535])|
| 104 |79.201`μs`|79.412`μs` `0.27%`|86.666`μs` `9.43%`|bench_lib.Nan.time_nanmean(200, 90.0)|
| 105 |74.467`μs`|81.433`μs` `9.35%`|75.149`μs` `0.92%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 2, 'd')|
| 106 |15.412`μs`|15.500`μs` `0.57%`|16.843`μs` `9.28%`|bench_ma.Indexing.time_1d(False, 2, 100)|
| 107 |978.155`μs`|999.191`μs` `2.15%`|1.069`ms` `9.27%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint8'>, 64])|
| 108 |276.505`μs`|284.138`μs` `2.76%`|302.062`μs` `9.24%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint16'>, 1535])|
| 109 |34.404`μs`|34.600`μs` `0.57%`|37.582`μs` `9.24%`|bench_lib.Nan.time_nancumprod(200, 50.0)|
| 110 |78.253`μs`|79.550`μs` `1.66%`|85.471`μs` `9.22%`|bench_lib.Nan.time_nanmean(200, 0.1)|
| 111 |325.830`μs`|340.420`μs` `4.48%`|355.762`μs` `9.19%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint64'>, 2047])|
| 112 |2.609`μs`|2.719`μs` `4.24%`|2.848`μs` `9.16%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype(array([5]))|
| 113 |7.204`μs`|7.864`μs` `9.16%`|7.511`μs` `4.26%`|bench_scalar.ScalarMath.time_addition_pyint('complex128')|
| 114 |440.768`μs`|444.644`μs` `0.88%`|481.025`μs` `9.13%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint32'>, 2047])|
| 115 |155.084`μs`|157.141`μs` `1.33%`|169.235`μs` `9.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 4, 'd')|
| 116 |317.800`μs`|346.587`μs` `9.06%`|339.533`μs` `6.84%`|bench_random.RNG.time_raw('numpy')|
| 117 |16.869`μs`|16.958`μs` `0.53%`|18.388`μs` `9.01%`|bench_ma.Indexing.time_1d(True, 2, 100)|
| 118 |1.505`ms`|1.640`ms` `8.93%`|1.511`ms` `0.37%`|bench_lib.Nan.time_nancumprod(200000, 0)|
| 119 |4.624`ms`|4.837`ms` `4.60%`|5.027`ms` `8.71%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'numpy.int32'>)|
| 120 |18.948`μs`|20.588`μs` `8.66%`|19.996`μs` `5.53%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 2, 'D')|
| 121 |8.574`μs`|8.711`μs` `1.59%`|9.302`μs` `8.49%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'int16')|
| 122 |161.193`μs`|162.382`μs` `0.74%`|174.869`μs` `8.48%`|bench_core.Temporaries.time_mid2|
| 123 |16.706`μs`|18.119`μs` `8.46%`|17.423`μs` `4.29%`|bench_ma.Indexing.time_0d(True, 1, 100)|
| 124 |43.417`μs`|46.144`μs` `6.28%`|47.081`μs` `8.44%`|bench_core.PackBits.time_packbits_axis1(<class 'bool'>)|
| 125 |52.699`μs`|53.687`μs` `1.88%`|57.063`μs` `8.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 1, 'f')|
| 126 |436.508`μs`|439.900`μs` `0.78%`|472.484`μs` `8.24%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint32'>, 1535])|
| 127 |151.290`μs`|156.339`μs` `3.34%`|163.566`μs` `8.11%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 4, 'f')|
| 128 |709.560`μs`|712.040`μs` `0.35%`|767.107`μs` `8.11%`|bench_function_base.Sort.time_sort('heap', 'int64', ('random',))|
| 129 |3.789`μs`|4.088`μs` `7.90%`|3.858`μs` `1.84%`|bench_ma.Indexing.time_scalar(False, 1, 1000)|
| 130 |139.096`μs`|139.675`μs` `0.42%`|149.994`μs` `7.84%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 1, 'f')|
| 131 |739.121`μs`|795.079`μs` `7.57%`|796.829`μs` `7.81%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint64'>, 1535])|
| 132 |2.942`μs`|2.993`μs` `1.71%`|3.172`μs` `7.80%`|bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs(1)|
| 133 |894.600`μs`|929.327`μs` `3.88%`|964.327`μs` `7.79%`|bench_random.RNG.time_normal_zig('SFC64')|
| 134 |351.407`μs`|354.907`μs` `1.00%`|378.520`μs` `7.72%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint16'>, 2047])|
| 135 |173.152`μs`|179.176`μs` `3.48%`|186.420`μs` `7.66%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 2, 'd')|
| 136 |4.033`ms`|4.158`ms` `3.09%`|4.340`ms` `7.61%`|bench_linalg.Einsum.time_einsum_noncon_outer(<class 'numpy.float32'>)|
| 137 |55.581`μs`|57.081`μs` `2.70%`|59.730`μs` `7.46%`|bench_shape_base.Block.time_3d(10, 'copy')|
| 138 |264.005`μs`|264.695`μs` `0.26%`|283.640`μs` `7.44%`|bench_random.RNG.time_32bit('PCG64')|
| 139 |1.190`ms`|1.221`ms` `2.60%`|1.277`ms` `7.31%`|bench_random.Randint_dtype.time_randint_slow('uint16')|
| 140 |2.146`ms`|2.302`ms` `7.25%`|2.177`ms` `1.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 2, 'f')|
| 141 |1.532`ms`|1.642`ms` `7.20%`|1.574`ms` `2.75%`|bench_lib.Nan.time_nancumprod(200000, 0.1)|
| 142 |314.749`μs`|316.885`μs` `0.68%`|337.358`μs` `7.18%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint16'>, 95])|
| 143 |16.452`μs`|17.405`μs` `5.79%`|17.623`μs` `7.12%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 1, 'D')|
| 144 |312.551`μs`|316.389`μs` `1.23%`|334.777`μs` `7.11%`|bench_random.Randint_dtype.time_randint_fast('uint32')|
| 145 |56.008`μs`|58.237`μs` `3.98%`|59.982`μs` `7.09%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 2, 'f')|
| 146 |22.498`μs`|22.882`μs` `1.71%`|24.091`μs` `7.08%`|bench_lib.Nan.time_nanmax(200, 90.0)|
| 147 |3.913`μs`|4.189`μs` `7.05%`|4.090`μs` `4.53%`|bench_ma.Indexing.time_scalar(False, 2, 1000)|
| 148 |22.583`μs`|22.976`μs` `1.74%`|24.168`μs` `7.02%`|bench_lib.Nan.time_nanmin(200, 0)|
| 149 |266.172`μs`|269.246`μs` `1.15%`|284.753`μs` `6.98%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint16'>, 1535])|
| 150 |13.709`μs`|14.654`μs` `6.89%`|13.808`μs` `0.72%`|bench_core.CorrConv.time_convolve(50, 100, 'same')|
| 151 |12.838`μs`|13.040`μs` `1.58%`|13.722`μs` `6.88%`|bench_shape_base.Block.time_3d(1, 'copy')|
| 152 |2.860`ms`|2.898`ms` `1.33%`|3.057`ms` `6.88%`|bench_lib.Nan.time_nanvar(200000, 90.0)|
| 153 |80.980`μs`|83.292`μs` `2.86%`|86.541`μs` `6.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 1, 'd')|
| 154 |359.123`μs`|363.093`μs` `1.11%`|383.676`μs` `6.84%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint16'>, 1535])|
| 155 |5.643`μs`|5.678`μs` `0.63%`|6.021`μs` `6.70%`|bench_io.Copy.time_strided_assign('int16')|
| 156 |10.397`μs`|10.592`μs` `1.87%`|11.089`μs` `6.65%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 2, 'F')|
| 157 |60.253`μs`|60.587`μs` `0.55%`|64.260`μs` `6.65%`|bench_shape_base.Block2D.time_block2d((32, 32), 'uint32', (2, 2))|
| 158 |912.790`ns`|914.961`ns` `0.24%`|973.450`ns` `6.65%`|bench_array_coercion.ArrayCoercionSmall.time_array(5)|
| 159 |2.625`ms`|2.724`ms` `3.78%`|2.796`ms` `6.52%`|bench_lib.Nan.time_nancumprod(200000, 50.0)|
| 160 |48.991`μs`|52.163`μs` `6.47%`|50.166`μs` `2.40%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'numpy.int32'>)|
| 161 |1.141`ms`|1.142`ms` `0.07%`|1.215`ms` `6.45%`|bench_lib.Nan.time_nanargmax(200000, 0)|
| 162 |3.812`μs`|4.058`μs` `6.44%`|3.859`μs` `1.23%`|bench_ma.Indexing.time_scalar(False, 1, 100)|
| 163 |57.151`μs`|60.797`μs` `6.38%`|57.992`μs` `1.47%`|bench_linalg.Einsum.time_einsum_noncon_mul(<class 'numpy.float32'>)|
| 164 |1.619`ms`|1.644`ms` `1.55%`|1.721`ms` `6.31%`|bench_lib.Nan.time_nancumprod(200000, 2.0)|
| 165 |94.558`μs`|98.346`μs` `4.01%`|100.505`μs` `6.29%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 4, 'd')|
| 166 |356.290`μs`|378.652`μs` `6.28%`|359.387`μs` `0.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 1, 'f')|
| 167 |150.668`μs`|151.084`μs` `0.28%`|160.085`μs` `6.25%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 4, 'f')|
| 168 |20.513`μs`|20.764`μs` `1.22%`|21.795`μs` `6.25%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'numpy.int64'>)|
| 169 |758.130`μs`|805.046`μs` `6.19%`|797.079`μs` `5.14%`|bench_ufunc.UFunc.time_ufunc_types('frexp')|
| 170 |3.482`μs`|3.697`μs` `6.17%`|3.494`μs` `0.35%`|bench_ma.Indexing.time_scalar(True, 1, 1000)|
| 171 |3.905`μs`|4.146`μs` `6.15%`|3.995`μs` `2.30%`|bench_ma.Indexing.time_scalar(False, 2, 10)|
| 172 |61.641`μs`|63.491`μs` `3.00%`|65.413`μs` `6.12%`|bench_linalg.Einsum.time_einsum_sum_mul(<class 'numpy.float64'>)|
| 173 |192.442`μs`|204.208`μs` `6.11%`|195.864`μs` `1.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 4, 'd')|
| 174 |3.480`μs`|3.692`μs` `6.10%`|3.513`μs` `0.95%`|bench_ma.Indexing.time_scalar(True, 1, 100)|
| 175 |1.025`μs`|1.061`μs` `3.50%`|1.087`μs` `6.10%`|bench_scalar.ScalarMath.time_abs('int32')|
| 176 |28.963`ms`|30.720`ms` `6.07%`|29.145`ms` `0.63%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('complex128', 100000)|
| 177 |45.241`μs`|46.479`μs` `2.74%`|47.986`μs` `6.07%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'object'>)|
| 178 |38.871`μs`|39.460`μs` `1.52%`|41.223`μs` `6.05%`|bench_lib.Nan.time_nanprod(200, 50.0)|
| 179 |608.511`μs`|609.682`μs` `0.19%`|644.741`μs` `5.95%`|bench_function_base.Sort.time_sort('heap', 'float64', ('sorted_block', 10))|
| 180 |64.504`μs`|65.541`μs` `1.61%`|68.293`μs` `5.87%`|bench_linalg.Einsum.time_einsum_noncon_sum_mul2(<class 'numpy.float64'>)|
| 181 |3.921`μs`|4.149`μs` `5.83%`|3.960`μs` `1.02%`|bench_ma.Indexing.time_scalar(False, 2, 100)|
| 182 |51.402`μs`|54.365`μs` `5.76%`|54.396`μs` `5.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 2, 'f')|
| 183 |39.871`μs`|42.181`μs` `5.80%`|40.781`μs` `2.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 1, 'd')|
| 184 |34.298`μs`|34.338`μs` `0.12%`|36.277`μs` `5.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 1, 'f')|
| 185 |103.876`μs`|109.849`μs` `5.75%`|105.136`μs` `1.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 1, 'f')|
| 186 |154.205`μs`|162.955`μs` `5.67%`|158.876`μs` `3.03%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 4, 'f')|
| 187 |22.496`μs`|22.790`μs` `1.30%`|23.771`μs` `5.67%`|bench_lib.Nan.time_nanmax(200, 50.0)|
| 188 |143.342`μs`|151.378`μs` `5.61%`|147.082`μs` `2.61%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 2, 'f')|
| 189 |425.476`μs`|449.264`μs` `5.59%`|428.104`μs` `0.62%`|bench_function_base.Sort.time_argsort('quick', 'int64', ('sorted_block', 100))|
| 190 |16.717`μs`|17.014`μs` `1.78%`|17.645`μs` `5.55%`|bench_ma.Indexing.time_0d(True, 2, 100)|
| 191 |2.863`ms`|2.903`ms` `1.40%`|3.022`ms` `5.55%`|bench_lib.Nan.time_nanstd(200000, 90.0)|
| 192 |2.031`ms`|2.144`ms` `5.54%`|2.050`ms` `0.92%`|bench_lib.Nan.time_nancumsum(200000, 90.0)|
| 193 |144.965`μs`|145.366`μs` `0.28%`|152.988`μs` `5.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 1, 'f')|
| 194 |1.707`μs`|1.721`μs` `0.80%`|1.801`μs` `5.51%`|bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs(5)|
| 195 |59.381`μs`|62.623`μs` `5.46%`|62.162`μs` `4.68%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'numpy.int16'>)|
| 196 |35.777`μs`|37.716`μs` `5.42%`|35.906`μs` `0.36%`|bench_ma.UFunc.time_scalar(False, True, 10)|
| 197 |45.640`μs`|46.496`μs` `1.88%`|48.109`μs` `5.41%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'numpy.int32'>)|
| 198 |1.530`ms`|1.613`ms` `5.41%`|1.573`ms` `2.84%`|bench_lib.Nan.time_nancumsum(200000, 0.1)|
| 199 |156.551`μs`|164.382`μs` `5.00%`|164.941`μs` `5.36%`|bench_linalg.Einsum.time_einsum_noncon_multiply(<class 'numpy.float64'>)|
| 200 |8.166`μs`|8.526`μs` `4.41%`|8.596`μs` `5.26%`|bench_scalar.ScalarMath.time_power_of_two('complex128')|
| 201 |388.607`μs`|393.234`μs` `1.19%`|409.064`μs` `5.26%`|bench_function_base.Sort.time_sort('quick', 'float64', ('sorted_block', 10))|
| 202 |35.897`μs`|37.786`μs` `5.26%`|36.166`μs` `0.75%`|bench_lib.Nan.time_nansum(200, 50.0)|
| 203 |116.974`μs`|117.197`μs` `0.19%`|123.084`μs` `5.22%`|bench_function_base.Sort.time_argsort('quick', 'float64', ('reversed',))|
| 204 |37.927`μs`|38.304`μs` `1.00%`|39.906`μs` `5.22%`|bench_linalg.Einsum.time_einsum_noncon_contig_outstride0(<class 'numpy.float64'>)|
| 205 |269.346`μs`|272.269`μs` `1.09%`|283.372`μs` `5.21%`|bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'numpy.int16'>)|
| 206 |273.505`μs`|277.964`μs` `1.63%`|287.678`μs` `5.18%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint32'>, 1535])|
| 207 |8.196`μs`|8.608`μs` `5.03%`|8.331`μs` `1.65%`|bench_scalar.ScalarMath.time_power_of_two('complex256')|
| 208 |2.338`ms`|2.453`ms` `4.94%`|2.363`ms` `1.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 4, 'f')|
| 209 |76.187`μs`|77.320`μs` `1.49%`|79.934`μs` `4.92%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 2, 'd')|
| 210 |944.268`μs`|952.426`μs` `0.86%`|990.343`μs` `4.88%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 2, 'd')|
| 211 |48.562`μs`|50.915`μs` `4.85%`|49.000`μs` `0.90%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 2, 'd')|
| 212 |122.421`μs`|128.342`μs` `4.84%`|122.632`μs` `0.17%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 1, 'd')|
| 213 |323.638`μs`|329.170`μs` `1.71%`|339.200`μs` `4.81%`|bench_random.Randint.time_randint_fast|
| 214 |1.199`μs`|1.207`μs` `0.71%`|1.256`μs` `4.78%`|bench_overrides.ArrayFunction.time_mock_concatenate_duck|
| 215 |14.492`μs`|14.720`μs` `1.57%`|15.184`μs` `4.77%`|bench_reduce.MinMax.time_min(<class 'numpy.float32'>)|
| 216 |434.704`μs`|455.400`μs` `4.76%`|434.712`μs` `0.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 1, 'f')|
| 217 |15.271`μs`|15.376`μs` `0.69%`|15.996`μs` `4.75%`|bench_ma.Indexing.time_0d(False, 1, 100)|
| 218 |82.286`μs`|86.182`μs` `4.74%`|83.571`μs` `1.56%`|bench_linalg.Linalg.time_op('norm', 'int16')|
| 219 |427.950`μs`|431.824`μs` `0.91%`|448.200`μs` `4.73%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint64'>, 95])|
| 220 |27.836`μs`|29.151`μs` `4.73%`|28.908`μs` `3.85%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 4, 'D')|
| 221 |9.854`μs`|9.905`μs` `0.52%`|10.312`μs` `4.65%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 1, 'F')|
| 222 |42.781`μs`|44.089`μs` `3.06%`|44.760`μs` `4.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 1, 'f')|
| 223 |145.640`μs`|152.319`μs` `4.59%`|148.604`μs` `2.04%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 1, 'd')|
| 224 |94.171`μs`|94.262`μs` `0.10%`|98.469`μs` `4.56%`|bench_lib.Nan.time_nanmedian(200, 2.0)|
| 225 |300.261`μs`|301.370`μs` `0.37%`|313.867`μs` `4.53%`|bench_function_base.Sort.time_sort('quick', 'float64', ('sorted_block', 1000))|
| 226 |317.812`μs`|324.711`μs` `2.17%`|332.200`μs` `4.53%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint64'>, 2047])|
| 227 |98.337`μs`|100.593`μs` `2.29%`|102.788`μs` `4.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 2, 'd')|
| 228 |575.511`μs`|581.394`μs` `1.02%`|601.311`μs` `4.48%`|bench_ufunc.UFunc.time_ufunc_types('greater')|
| 229 |430.604`μs`|431.129`μs` `0.12%`|449.879`μs` `4.48%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint64'>, 2047])|
| 230 |47.755`μs`|49.878`μs` `4.45%`|48.651`μs` `1.88%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'numpy.int16'>)|
| 231 |1.956`ms`|1.962`ms` `0.30%`|2.042`ms` `4.42%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'numpy.int64'>)|
| 232 |2.337`μs`|2.440`μs` `4.40%`|2.366`μs` `1.23%`|bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), out=(array(3.),)))|
| 233 |33.627`μs`|35.099`μs` `4.38%`|33.788`μs` `0.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 1, 'f')|
| 234 |119.661`μs`|124.851`μs` `4.34%`|124.246`μs` `3.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 1, 'd')|
| 235 |951.836`μs`|992.827`μs` `4.31%`|992.555`μs` `4.28%`|bench_random.RNG.time_raw('MT19937')|
| 236 |404.169`μs`|408.985`μs` `1.19%`|421.562`μs` `4.30%`|bench_function_base.Sort.time_argsort('quick', 'int16', ('sorted_block', 10))|
| 237 |3.812`μs`|3.975`μs` `4.28%`|3.902`μs` `2.34%`|bench_ma.Indexing.time_scalar(False, 1, 10)|
| 238 |57.460`μs`|58.355`μs` `1.56%`|59.906`μs` `4.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 4, 'f')|
| 239 |1.938`ms`|1.958`ms` `1.05%`|2.020`ms` `4.22%`|bench_lib.Nan.time_nanvar(200000, 0.1)|
| 240 |914.629`ns`|953.208`ns` `4.22%`|929.173`ns` `1.59%`|bench_scalar.ScalarMath.time_multiplication('float32')|
| 241 |22.137`μs`|22.676`μs` `2.43%`|23.070`μs` `4.21%`|bench_lib.Nan.time_nanmin(200, 0.1)|
| 242 |1.603`ms`|1.670`ms` `4.21%`|1.616`ms` `0.85%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'bool'>)|
| 243 |1.033`μs`|1.058`μs` `2.38%`|1.077`μs` `4.17%`|bench_scalar.ScalarMath.time_abs('int64')|
| 244 |58.957`μs`|61.406`μs` `4.15%`|60.302`μs` `2.28%`|bench_linalg.Einsum.time_einsum_sum_mul(<class 'numpy.float32'>)|
| 245 |39.516`μs`|39.726`μs` `0.53%`|41.145`μs` `4.12%`|bench_ufunc.UFunc.time_ufunc_types('bitwise_xor')|
| 246 |5.300`μs`|5.514`μs` `4.02%`|5.517`μs` `4.09%`|bench_scalar.ScalarMath.time_power_of_two('int64')|
| 247 |62.188`μs`|62.273`μs` `0.14%`|64.692`μs` `4.03%`|bench_linalg.Einsum.time_einsum_noncon_sum_mul(<class 'numpy.float32'>)|
| 248 |16.954`μs`|17.489`μs` `3.15%`|17.633`μs` `4.00%`|bench_ma.Indexing.time_0d(True, 2, 10)|
| 249 |11.942`μs`|12.416`μs` `3.97%`|12.087`μs` `1.21%`|bench_core.CorrConv.time_convolve(50, 100, 'valid')|
| 250 |477.768`μs`|496.641`μs` `3.95%`|489.459`μs` `2.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 1, 'd')|
| 251 |2.054`ms`|2.065`ms` `0.50%`|2.136`ms` `3.95%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 2, 'f')|
| 252 |53.099`μs`|55.191`μs` `3.94%`|54.046`μs` `1.78%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'numpy.int64'>)|
| 253 |151.749`μs`|157.717`μs` `3.93%`|155.155`μs` `2.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 2, 'd')|
| 254 |115.207`μs`|119.728`μs` `3.92%`|119.688`μs` `3.89%`|bench_linalg.Einsum.time_einsum_noncon_multiply(<class 'numpy.float32'>)|
| 255 |60.039`μs`|62.392`μs` `3.92%`|60.545`μs` `0.84%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 2, 'f')|
| 256 |30.893`μs`|31.595`μs` `2.27%`|32.103`μs` `3.92%`|bench_lib.Unique.time_unique(200, 0.1)|
| 257 |923.226`μs`|948.801`μs` `2.77%`|959.342`μs` `3.91%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 4, 'f')|
| 258 |163.929`μs`|165.739`μs` `1.10%`|170.300`μs` `3.89%`|bench_lib.Nan.time_nanstd(200, 0)|
| 259 |9.514`μs`|9.882`μs` `3.86%`|9.554`μs` `0.42%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'float32')|
| 260 |44.608`μs`|45.071`μs` `1.04%`|46.315`μs` `3.83%`|bench_linalg.Einsum.time_einsum_noncon_contig_contig(<class 'numpy.float32'>)|
| 261 |17.357`μs`|17.510`μs` `0.88%`|18.019`μs` `3.81%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 4, 'F')|
| 262 |53.466`μs`|54.003`μs` `1.00%`|55.501`μs` `3.81%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 1, 'd')|
| 263 |253.052`ms`|262.578`ms` `3.76%`|254.218`ms` `0.46%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'object'>)|
| 264 |58.631`μs`|60.814`μs` `3.72%`|59.050`μs` `0.72%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 1, 'd')|
| 265 |1.037`μs`|1.069`μs` `3.13%`|1.075`μs` `3.70%`|bench_scalar.ScalarMath.time_abs('int16')|
| 266 |933.518`μs`|937.175`μs` `0.39%`|968.009`μs` `3.69%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 2, 'f')|
| 267 |15.502`μs`|15.532`μs` `0.19%`|16.075`μs` `3.69%`|bench_ma.Indexing.time_0d(False, 2, 100)|
| 268 |182.799`μs`|184.053`μs` `0.69%`|189.531`μs` `3.68%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 4, 'd')|
| 269 |966.123`ns`|1.002`μs` `3.67%`|983.448`ns` `1.79%`|bench_array_coercion.ArrayCoercionSmall.time_asarray(1)|
| 270 |1.324`ms`|1.371`ms` `3.57%`|1.373`ms` `3.65%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'numpy.int16'>)|
| 271 |545.152`μs`|564.795`μs` `3.60%`|547.058`μs` `0.35%`|bench_function_base.Sort.time_argsort('heap', 'int16', ('reversed',))|
| 272 |20.297`μs`|20.618`μs` `1.58%`|21.028`μs` `3.60%`|bench_function_base.Sort.time_argsort('merge', 'float64', ('uniform',))|
| 273 |55.330`μs`|55.848`μs` `0.94%`|57.323`μs` `3.60%`|bench_scalar.ScalarMath.time_power_of_two('int32')|
| 274 |734.335`μs`|760.721`μs` `3.59%`|740.543`μs` `0.85%`|bench_function_base.Sort.time_argsort('heap', 'float64', ('sorted_block', 10))|
| 275 |17.410`μs`|17.712`μs` `1.74%`|18.030`μs` `3.56%`|bench_ma.Indexing.time_1d(True, 2, 1000)|
| 276 |847.203`μs`|867.883`μs` `2.44%`|877.354`μs` `3.56%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 1, 'f')|
| 277 |19.529`μs`|19.544`μs` `0.08%`|20.223`μs` `3.55%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'complex64')|
| 278 |8.557`μs`|8.723`μs` `1.94%`|8.861`μs` `3.55%`|bench_io.Copy.time_memcpy('complex64')|
| 279 |312.584`μs`|313.836`μs` `0.40%`|323.594`μs` `3.52%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint64'>, 95])|
| 280 |26.653`μs`|26.954`μs` `1.13%`|27.583`μs` `3.49%`|bench_ma.UFunc.time_scalar(False, False, 100)|
| 281 |1.276`μs`|1.291`μs` `1.21%`|1.320`μs` `3.48%`|bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray(5)|
| 282 |59.874`μs`|61.946`μs` `3.46%`|61.766`μs` `3.16%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'numpy.int16'>)|
| 283 |861.660`ns`|887.779`ns` `3.03%`|891.429`ns` `3.45%`|bench_array_coercion.ArrayCoercionSmall.time_asarray(5)|
| 284 |22.904`μs`|23.042`μs` `0.60%`|23.687`μs` `3.42%`|bench_lib.Nan.time_nanmax(200, 0.1)|
| 285 |1.899`ms`|1.963`ms` `3.42%`|1.950`ms` `2.73%`|bench_lib.Nan.time_nanmean(200000, 90.0)|
| 286 |161.442`μs`|166.952`μs` `3.41%`|163.735`μs` `1.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 4, 'd')|
| 287 |14.431`μs`|14.921`μs` `3.40%`|14.854`μs` `2.94%`|bench_reduce.MinMax.time_max(<class 'numpy.float32'>)|
| 288 |63.922`μs`|66.090`μs` `3.39%`|64.705`μs` `1.23%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'numpy.int32'>)|
| 289 |3.981`ms`|4.083`ms` `2.58%`|4.116`ms` `3.39%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'numpy.int16'>)|
| 290 |15.002`μs`|15.269`μs` `1.78%`|15.510`μs` `3.39%`|bench_ma.Indexing.time_1d(False, 1, 10)|
| 291 |64.642`μs`|65.431`μs` `1.22%`|66.830`μs` `3.38%`|bench_linalg.Einsum.time_einsum_noncon_sum_mul(<class 'numpy.float64'>)|
| 292 |22.498`μs`|22.636`μs` `0.61%`|23.251`μs` `3.35%`|bench_lib.Nan.time_nanmin(200, 90.0)|
| 293 |22.516`μs`|22.814`μs` `1.33%`|23.267`μs` `3.34%`|bench_lib.Nan.time_nanmin(200, 2.0)|
| 294 |4.969`μs`|5.135`μs` `3.33%`|5.090`μs` `2.44%`|bench_scalar.ScalarMath.time_addition_pyint('int64')|
| 295 |2.788`μs`|2.832`μs` `1.59%`|2.880`μs` `3.33%`|bench_ufunc.Custom.time_and_bool|
| 296 |65.011`μs`|67.173`μs` `3.33%`|65.796`μs` `1.21%`|bench_ma.UFunc.time_1d(True, False, 100)|
| 297 |2.448`μs`|2.489`μs` `1.67%`|2.529`μs` `3.31%`|bench_io.Copy.time_memcpy('int16')|
| 298 |4.076`μs`|4.211`μs` `3.31%`|4.142`μs` `1.63%`|bench_io.Copy.time_memcpy('float32')|
| 299 |8.331`μs`|8.606`μs` `3.30%`|8.530`μs` `2.39%`|bench_scalar.ScalarMath.time_power_of_two('float64')|
| 300 |2.948`ms`|2.963`ms` `0.52%`|3.045`ms` `3.30%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 4, 'd')|
| 301 |49.097`μs`|50.709`μs` `3.28%`|50.259`μs` `2.37%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'numpy.int64'>)|
| 302 |9.209`μs`|9.511`μs` `3.27%`|9.507`μs` `3.23%`|bench_core.UnpackBits.time_unpackbits_little|
| 303 |3.957`μs`|4.086`μs` `3.27%`|3.979`μs` `0.56%`|bench_itemselection.PutMask.time_sparse(False, 'complex128')|
| 304 |265.560`μs`|274.210`μs` `3.26%`|270.592`μs` `1.89%`|bench_core.CorrConv.time_convolve(100000, 10, 'valid')|
| 305 |340.303`μs`|341.487`μs` `0.35%`|351.343`μs` `3.24%`|bench_function_base.Sort.time_sort('quick', 'int64', ('sorted_block', 10))|
| 306 |16.671`μs`|16.849`μs` `1.07%`|17.209`μs` `3.23%`|bench_ma.Indexing.time_0d(True, 1, 10)|
| 307 |162.271`μs`|163.524`μs` `0.77%`|167.481`μs` `3.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 1, 'd')|
| 308 |1.451`ms`|1.474`ms` `1.59%`|1.498`ms` `3.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 2, 'd')|
| 309 |3.820`ms`|3.894`ms` `1.94%`|3.942`ms` `3.19%`|bench_ma.UFunc.time_2d(True, False, 1000)|
| 310 |90.219`μs`|93.053`μs` `3.14%`|90.534`μs` `0.35%`|bench_function_base.Sort.time_argsort('merge', 'int16', ('reversed',))|
| 311 |1.640`μs`|1.691`μs` `3.14%`|1.663`μs` `1.40%`|bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'numpy.int8'>)|
| 312 |3.364`μs`|3.367`μs` `0.10%`|3.469`μs` `3.13%`|bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'bool'>)|
| 313 |16.705`μs`|16.736`μs` `0.19%`|17.227`μs` `3.13%`|bench_ma.Indexing.time_0d(True, 1, 1000)|
| 314 |62.795`μs`|64.745`μs` `3.11%`|64.643`μs` `2.94%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'numpy.int32'>)|
| 315 |6.207`μs`|6.400`μs` `3.11%`|6.213`μs` `0.10%`|bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'numpy.int64'>)|
| 316 |1.294`ms`|1.303`ms` `0.71%`|1.334`ms` `3.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 4, 'd')|
| 317 |35.018`μs`|35.757`μs` `2.11%`|36.102`μs` `3.10%`|bench_function_base.Sort.time_sort('merge', 'int16', ('sorted_block', 10))|
| 318 |78.685`μs`|79.074`μs` `0.49%`|81.119`μs` `3.09%`|bench_lib.Nan.time_nanmean(200, 2.0)|
| 319 |54.421`μs`|56.083`μs` `3.06%`|54.998`μs` `1.06%`|bench_core.Core.time_eye_100|
| 320 |698.701`μs`|719.976`μs` `3.04%`|701.757`μs` `0.44%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 2, 'd')|
| 321 |78.667`μs`|79.489`μs` `1.05%`|81.062`μs` `3.04%`|bench_lib.Nan.time_nanmean(200, 0)|
| 322 |117.444`μs`|121.018`μs` `3.04%`|119.166`μs` `1.47%`|bench_linalg.Einsum.time_einsum_multiply(<class 'numpy.float32'>)|
| 323 |95.365`μs`|97.679`μs` `2.43%`|98.260`μs` `3.04%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 1, 'f')|
| 324 |22.595`μs`|23.002`μs` `1.80%`|23.277`μs` `3.02%`|bench_lib.Nan.time_nanmin(200, 50.0)|
| 325 |61.602`μs`|62.491`μs` `1.44%`|63.460`μs` `3.02%`|bench_linalg.Einsum.time_einsum_noncon_sum_mul2(<class 'numpy.float32'>)|
| 326 |141.526`μs`|142.248`μs` `0.51%`|145.762`μs` `2.99%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 1, 'f')|
| 327 |1.317`ms`|1.356`ms` `2.99%`|1.324`ms` `0.52%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'complex128')|
| 328 |74.231`μs`|76.277`μs` `2.76%`|76.449`μs` `2.99%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 2, 'd')|
| 329 |4.022`ms`|4.079`ms` `1.41%`|4.142`ms` `2.98%`|bench_lib.Nan.time_nanvar(200000, 50.0)|
| 330 |1.491`ms`|1.513`ms` `1.46%`|1.535`ms` `2.95%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 1, 'd')|
| 331 |349.159`μs`|359.458`μs` `2.95%`|352.822`μs` `1.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 4, 'f')|
| 332 |93.167`μs`|95.886`μs` `2.92%`|93.918`μs` `0.81%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 4, 'd')|
| 333 |36.080`μs`|37.129`μs` `2.91%`|36.332`μs` `0.70%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'bool'>)|
| 334 |1.744`μs`|1.794`μs` `2.91%`|1.752`μs` `0.46%`|bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'numpy.int64'>)|
| 335 |142.743`μs`|146.892`μs` `2.91%`|145.681`μs` `2.06%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 2, 'f')|
| 336 |57.140`μs`|58.798`μs` `2.90%`|57.634`μs` `0.86%`|bench_ufunc_strides.AVX_ldexp.time_ufunc('d', 2)|
| 337 |275.954`μs`|277.503`μs` `0.56%`|283.953`μs` `2.90%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint32'>, 1024])|
| 338 |1.357`ms`|1.396`ms` `2.89%`|1.380`ms` `1.71%`|bench_random.RNG.time_normal_zig('MT19937')|
| 339 |31.879`μs`|32.359`μs` `1.50%`|32.793`μs` `2.86%`|bench_shape_base.Block.time_block_simple_row_wise(10)|
| 340 |687.683`μs`|707.350`μs` `2.86%`|695.694`μs` `1.16%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 1, 'd')|
| 341 |1.337`ms`|1.348`ms` `0.77%`|1.375`ms` `2.85%`|bench_io.LoadtxtUseColsCSV.time_loadtxt_usecols_csv(2)|
| 342 |2.142`ms`|2.202`ms` `2.81%`|2.171`ms` `1.36%`|bench_linalg.Einsum.time_einsum_mul(<class 'numpy.float64'>)|
| 343 |53.780`μs`|53.990`μs` `0.39%`|55.286`μs` `2.80%`|bench_ma.UFunc.time_scalar_1d(False, False, 1000)|
| 344 |911.766`ns`|925.720`ns` `1.53%`|937.036`ns` `2.77%`|bench_scalar.ScalarMath.time_addition('complex64')|
| 345 |116.835`ms`|118.202`ms` `1.17%`|120.066`ms` `2.77%`|bench_import.Import.time_random|
| 346 |21.589`μs`|21.797`μs` `0.97%`|22.182`μs` `2.75%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 1, 'f')|
| 347 |1.269`ms`|1.269`ms` `0.03%`|1.304`ms` `2.75%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 2, 'd')|
| 348 |1.964`ms`|1.991`ms` `1.37%`|2.018`ms` `2.74%`|bench_linalg.Lstsq.time_numpy_linalg_lstsq_a__b_float64|
| 349 |161.782`μs`|163.840`μs` `1.27%`|166.219`μs` `2.74%`|bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'numpy.int16'>)|
| 350 |1.167`μs`|1.199`μs` `2.74%`|1.189`μs` `1.92%`|bench_core.Core.time_empty_100|
| 351 |2.926`μs`|3.006`μs` `2.73%`|2.970`μs` `1.49%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype(5)|
| 352 |54.917`μs`|56.029`μs` `2.02%`|56.413`μs` `2.72%`|bench_ma.UFunc.time_1d(True, True, 100)|
| 353 |59.956`μs`|60.924`μs` `1.62%`|61.575`μs` `2.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 2, 'f')|
| 354 |2.709`ms`|2.782`ms` `2.69%`|2.718`ms` `0.33%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'numpy.int16'>)|
| 355 |2.304`μs`|2.366`μs` `2.69%`|2.327`μs` `1.01%`|bench_core.Core.time_array_empty|
| 356 |36.034`μs`|36.282`μs` `0.69%`|36.988`μs` `2.65%`|bench_ma.UFunc.time_scalar(True, False, 1000)|
| 357 |4.348`μs`|4.381`μs` `0.77%`|4.463`μs` `2.64%`|bench_array_coercion.ArrayCoercionSmall.time_array_no_copy([1])|
| 358 |64.045`μs`|65.016`μs` `1.52%`|65.731`μs` `2.63%`|bench_ma.Concatenate.time_it('ndarray', 2)|
| 359 |1.315`ms`|1.349`ms` `2.57%`|1.325`ms` `0.77%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'object'>)|
| 360 |25.677`μs`|26.336`μs` `2.57%`|26.010`μs` `1.30%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 1, 'D')|
| 361 |28.571`μs`|29.034`μs` `1.62%`|29.305`μs` `2.57%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 4, 'F')|
| 362 |31.458`μs`|31.702`μs` `0.78%`|32.264`μs` `2.56%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'object'>)|
| 363 |2.957`ms`|3.033`ms` `2.56%`|2.960`ms` `0.08%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('complex128', 10000)|
| 364 |1.784`ms`|1.830`ms` `2.55%`|1.797`ms` `0.72%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 4, 'f')|
| 365 |144.270`μs`|147.917`μs` `2.53%`|144.649`μs` `0.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 2, 'f')|
| 366 |2.043`ms`|2.095`ms` `2.52%`|2.078`ms` `1.72%`|bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'numpy.int64'>)|
| 367 |918.585`ns`|941.648`ns` `2.51%`|931.740`ns` `1.43%`|bench_scalar.ScalarMath.time_multiplication('int16')|
| 368 |157.206`μs`|161.132`μs` `2.50%`|157.279`μs` `0.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 1, 'd')|
| 369 |26.669`μs`|27.335`μs` `2.50%`|26.825`μs` `0.58%`|bench_core.Core.time_dstack_l|
| 370 |117.530`ms`|119.261`ms` `1.47%`|120.441`ms` `2.48%`|bench_import.Import.time_matlib|
| 371 |1.590`ms`|1.615`ms` `1.58%`|1.629`ms` `2.47%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint64'>, 1024])|
| 372 |36.474`μs`|36.782`μs` `0.84%`|37.373`μs` `2.46%`|bench_indexing.ScalarIndexing.time_assign(2)|
| 373 |24.024`ms`|24.103`ms` `0.33%`|24.616`ms` `2.46%`|bench_reduce.AddReduce.time_axis_0|
| 374 |49.680`μs`|49.987`μs` `0.62%`|50.901`μs` `2.46%`|bench_ma.UFunc.time_scalar_1d(False, False, 10)|
| 375 |6.779`μs`|6.946`μs` `2.45%`|6.930`μs` `2.22%`|bench_io.CopyTo.time_copyto_dense|
| 376 |41.803`μs`|41.991`μs` `0.45%`|42.821`μs` `2.44%`|bench_io.LoadtxtCSVComments.time_comment_loadtxt_csv(100)|
| 377 |52.229`μs`|53.149`μs` `1.76%`|53.501`μs` `2.43%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 1, 'f')|
| 378 |67.476`μs`|69.116`μs` `2.43%`|67.902`μs` `0.63%`|bench_function_base.Sort.time_argsort('quick', 'int16', ('uniform',))|
| 379 |398.541`μs`|399.927`μs` `0.35%`|408.196`μs` `2.42%`|bench_function_base.Sort.time_sort('heap', 'int16', ('reversed',))|
| 380 |19.819`μs`|20.292`μs` `2.38%`|20.011`μs` `0.96%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'numpy.int16'>)|
| 381 |29.615`ms`|30.065`ms` `1.52%`|30.319`ms` `2.38%`|bench_io.LoadtxtCSVComments.time_comment_loadtxt_csv(100000)|
| 382 |2.359`ms`|2.415`ms` `2.36%`|2.398`ms` `1.66%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'complex256')|
| 383 |96.090`μs`|98.337`μs` `2.34%`|97.842`μs` `1.82%`|bench_core.VarComplex.time_var(1000)|
| 384 |466.108`μs`|472.026`μs` `1.27%`|476.917`μs` `2.32%`|bench_function_base.Sort.time_argsort('heap', 'int64', ('reversed',))|
| 385 |660.212`μs`|674.040`μs` `2.09%`|675.506`μs` `2.32%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'int64')|
| 386 |128.120`μs`|128.288`μs` `0.13%`|131.084`μs` `2.31%`|bench_shape_base.Block2D.time_block2d((16, 16), 'uint64', (4, 4))|
| 387 |53.668`μs`|54.901`μs` `2.30%`|54.465`μs` `1.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 1, 'f')|
| 388 |76.773`μs`|77.105`μs` `0.43%`|78.525`μs` `2.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 2, 'd')|
| 389 |48.462`μs`|48.904`μs` `0.91%`|49.568`μs` `2.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 4, 'f')|
| 390 |10.287`μs`|10.513`μs` `2.21%`|10.520`μs` `2.26%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'int32')|
| 391 |3.725`μs`|3.809`μs` `2.25%`|3.786`μs` `1.63%`|bench_itemselection.PutMask.time_sparse(False, 'int32')|
| 392 |10.478`μs`|10.608`μs` `1.24%`|10.714`μs` `2.25%`|bench_scalar.ScalarMath.time_addition_pyint('int32')|
| 393 |7.491`μs`|7.660`μs` `2.25%`|7.522`μs` `0.40%`|bench_scalar.ScalarMath.time_addition_pyint('float64')|
| 394 |1.298`ms`|1.328`ms` `2.25%`|1.302`ms` `0.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 4, 'd')|
| 395 |164.692`μs`|166.090`μs` `0.85%`|168.390`μs` `2.25%`|bench_lib.Nan.time_nanstd(200, 90.0)|
| 396 |16.442`μs`|16.479`μs` `0.22%`|16.810`μs` `2.24%`|bench_ma.Indexing.time_1d(True, 1, 10)|
| 397 |45.530`μs`|46.526`μs` `2.19%`|46.544`μs` `2.23%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'object'>)|
| 398 |8.894`ms`|9.091`ms` `2.22%`|8.898`ms` `0.04%`|bench_core.CorrConv.time_correlate(100000, 100, 'valid')|
| 399 |504.247`μs`|512.755`μs` `1.69%`|515.437`μs` `2.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 2, 'd')|
| 400 |35.980`μs`|36.014`μs` `0.09%`|36.777`μs` `2.22%`|bench_ma.UFunc.time_scalar(False, True, 1000)|
| 401 |198.938`μs`|199.719`μs` `0.39%`|203.342`μs` `2.21%`|bench_reduce.ArgMax.time_argmax(<class 'numpy.float32'>)|
| 402 |95.645`μs`|97.763`μs` `2.21%`|97.081`μs` `1.50%`|bench_shape_base.Block.time_3d(1, 'block')|
| 403 |1.632`ms`|1.668`ms` `2.20%`|1.633`ms` `0.06%`|bench_lib.Nan.time_nancumsum(200000, 2.0)|
| 404 |83.425`μs`|85.215`μs` `2.15%`|85.257`μs` `2.20%`|bench_linalg.Linalg.time_op('norm', 'float64')|
| 405 |38.246`μs`|38.654`μs` `1.07%`|39.086`μs` `2.20%`|bench_linalg.Einsum.time_einsum_noncon_contig_outstride0(<class 'numpy.float32'>)|
| 406 |37.693`μs`|38.261`μs` `1.50%`|38.521`μs` `2.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 1, 'd')|
| 407 |25.360`ms`|25.432`ms` `0.28%`|25.916`ms` `2.19%`|bench_linalg.Eindot.time_dot_trans_at_a|
| 408 |15.337`μs`|15.448`μs` `0.73%`|15.673`μs` `2.19%`|bench_ma.Indexing.time_0d(False, 1, 10)|
| 409 |16.072`μs`|16.272`μs` `1.25%`|16.423`μs` `2.19%`|bench_function_base.Sort.time_sort('merge', 'float64', ('ordered',))|
| 410 |1.214`ms`|1.227`ms` `1.06%`|1.241`ms` `2.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 2, 'f')|
| 411 |81.325`μs`|81.493`μs` `0.21%`|83.093`μs` `2.17%`|bench_function_base.Sort.time_sort('quick', 'int64', ('reversed',))|
| 412 |118.146`ms`|120.696`ms` `2.16%`|118.211`ms` `0.05%`|bench_import.Import.time_numpy_inspect|
| 413 |1.018`μs`|1.040`μs` `2.16%`|1.040`μs` `2.14%`|bench_scalar.ScalarMath.time_multiplication('float16')|
| 414 |34.864`μs`|35.602`μs` `2.12%`|35.611`μs` `2.14%`|bench_lib.Nan.time_nanprod(200, 0.1)|
| 415 |5.334`μs`|5.448`μs` `2.14%`|5.362`μs` `0.52%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'int16')|
| 416 |1.482`ms`|1.514`ms` `2.12%`|1.510`ms` `1.91%`|bench_lib.Nan.time_nanmean(200000, 2.0)|
| 417 |1.697`ms`|1.700`ms` `0.16%`|1.733`ms` `2.11%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 1, 'f')|
| 418 |52.501`μs`|53.306`μs` `1.53%`|53.610`μs` `2.11%`|bench_lib.Nan.time_nanargmin(200, 0.1)|
| 419 |4.962`μs`|5.067`μs` `2.10%`|5.044`μs` `1.65%`|bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs([1])|
| 420 |1.019`μs`|1.021`μs` `0.27%`|1.040`μs` `2.09%`|bench_scalar.ScalarMath.time_addition('float16')|
| 421 |452.601`μs`|454.171`μs` `0.35%`|462.046`μs` `2.09%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 4, 'f')|
| 422 |168.360`μs`|169.791`μs` `0.85%`|171.860`μs` `2.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 2, 'd')|
| 423 |90.320`μs`|91.434`μs` `1.23%`|92.191`μs` `2.07%`|bench_ma.UFunc.time_scalar_1d(False, True, 1000)|
| 424 |911.303`ns`|913.847`ns` `0.28%`|930.087`ns` `2.06%`|bench_scalar.ScalarMath.time_multiplication('int64')|
| 425 |15.354`μs`|15.466`μs` `0.73%`|15.670`μs` `2.06%`|bench_ma.Indexing.time_1d(False, 2, 10)|
| 426 |2.829`ms`|2.842`ms` `0.47%`|2.887`ms` `2.05%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float64', 10000)|
| 427 |9.369`μs`|9.561`μs` `2.05%`|9.504`μs` `1.44%`|bench_reduce.SmallReduction.time_small|
| 428 |3.972`μs`|4.053`μs` `2.05%`|3.990`μs` `0.47%`|bench_itemselection.PutMask.time_sparse(False, 'float64')|
| 429 |17.094`μs`|17.443`μs` `2.05%`|17.311`μs` `1.27%`|bench_io.Copy.time_memcpy('complex128')|
| 430 |100.051`μs`|102.096`μs` `2.04%`|101.432`μs` `1.38%`|bench_lib.Nan.time_nanmax(200000, 50.0)|
| 431 |57.408`μs`|58.574`μs` `2.03%`|58.318`μs` `1.58%`|bench_core.Core.time_identity_100|
| 432 |2.741`ms`|2.796`ms` `2.02%`|2.748`ms` `0.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 2, 'd')|
| 433 |3.412`μs`|3.425`μs` `0.40%`|3.480`μs` `2.02%`|bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs(5)|
| 434 |39.092`μs`|39.860`μs` `1.96%`|39.880`μs` `2.01%`|bench_ma.UFunc.time_2d(False, False, 10)|
| 435 |164.339`μs`|165.916`μs` `0.96%`|167.619`μs` `2.00%`|bench_lib.Nan.time_nanstd(200, 0.1)|
| 436 |10.338`ms`|10.543`ms` `1.98%`|10.391`ms` `0.51%`|bench_core.CorrConv.time_convolve(1000, 10000, 'full')|
| 437 |127.266`μs`|129.780`μs` `1.97%`|127.871`μs` `0.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 4, 'd')|
| 438 |920.797`ns`|930.214`ns` `1.02%`|938.868`ns` `1.96%`|bench_scalar.ScalarMath.time_addition('int16')|
| 439 |14.678`μs`|14.839`μs` `1.10%`|14.964`μs` `1.95%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'bool'>)|
| 440 |58.464`μs`|59.588`μs` `1.92%`|58.517`μs` `0.09%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 4, 'f')|
| 441 |38.219`μs`|38.559`μs` `0.89%`|38.954`μs` `1.92%`|bench_function_base.Sort.time_sort('merge', 'int16', ('sorted_block', 1000))|
| 442 |137.603`μs`|140.248`μs` `1.92%`|139.464`μs` `1.35%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 1, 'f')|
| 443 |61.087`μs`|62.141`μs` `1.73%`|62.239`μs` `1.89%`|bench_linalg.Einsum.time_einsum_sum_mul2(<class 'numpy.float64'>)|
| 444 |61.384`μs`|61.419`μs` `0.06%`|62.533`μs` `1.87%`|bench_ma.UFunc.time_scalar_1d(True, True, 100)|
| 445 |104.201`μs`|104.309`μs` `0.10%`|106.151`μs` `1.87%`|bench_function_base.Median.time_odd|
| 446 |60.731`μs`|61.866`μs` `1.87%`|60.853`μs` `0.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 2, 'f')|
| 447 |158.488`μs`|159.724`μs` `0.78%`|161.448`μs` `1.87%`|bench_lib.Nan.time_nanvar(200, 0)|
| 448 |146.259`μs`|148.090`μs` `1.25%`|148.988`μs` `1.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 4, 'f')|
| 449 |19.196`μs`|19.554`μs` `1.86%`|19.416`μs` `1.14%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'numpy.int64'>)|
| 450 |4.316`μs`|4.396`μs` `1.85%`|4.394`μs` `1.81%`|bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'numpy.int16'>)|
| 451 |59.682`μs`|60.415`μs` `1.23%`|60.778`μs` `1.84%`|bench_linalg.Einsum.time_einsum_sum_mul2(<class 'numpy.float32'>)|
| 452 |75.503`μs`|75.694`μs` `0.25%`|76.879`μs` `1.82%`|bench_function_base.Sort.time_argsort('quick', 'float64', ('ordered',))|
| 453 |4.027`ms`|4.098`ms` `1.77%`|4.100`ms` `1.82%`|bench_function_base.Median.time_wide|
| 454 |5.766`μs`|5.870`μs` `1.81%`|5.768`μs` `0.04%`|bench_reduce.AnyAll.time_all_fast|
| 455 |61.408`μs`|61.882`μs` `0.77%`|62.509`μs` `1.79%`|bench_ma.UFunc.time_2d(True, True, 10)|
| 456 |19.784`μs`|19.839`μs` `0.28%`|20.139`μs` `1.79%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'numpy.int8'>)|
| 457 |41.321`μs`|42.060`μs` `1.79%`|41.564`μs` `0.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 2, 'f')|
| 458 |1.755`ms`|1.786`ms` `1.78%`|1.765`ms` `0.58%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 2, 'f')|
| 459 |61.828`μs`|62.053`μs` `0.36%`|62.927`μs` `1.78%`|bench_linalg.Linalg.time_op('norm', 'float32')|
| 460 |76.458`μs`|77.808`μs` `1.77%`|76.620`μs` `0.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 4, 'f')|
| 461 |87.923`μs`|88.278`μs` `0.40%`|89.468`μs` `1.76%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 1, 'd')|
| 462 |127.479`μs`|128.405`μs` `0.73%`|129.716`μs` `1.76%`|bench_ma.UFunc.time_2d(True, False, 100)|
| 463 |1.038`ms`|1.056`ms` `1.75%`|1.047`ms` `0.88%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 2, 'd')|
| 464 |3.206`ms`|3.262`ms` `1.75%`|3.228`ms` `0.71%`|bench_lib.Nan.time_nanquantile(200000, 2.0)|
| 465 |573.248`μs`|576.811`μs` `0.62%`|583.242`μs` `1.74%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 1, 'f')|
| 466 |1.000`ms`|1.017`ms` `1.74%`|1.002`ms` `0.17%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint8'>, 95])|
| 467 |117.421`ms`|118.167`ms` `0.64%`|119.458`ms` `1.74%`|bench_import.Import.time_ma|
| 468 |2.042`ms`|2.056`ms` `0.68%`|2.077`ms` `1.72%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'numpy.int64'>)|
| 469 |145.003`μs`|146.035`μs` `0.71%`|147.487`μs` `1.71%`|bench_random.Randint_dtype.time_randint_slow('bool')|
| 470 |48.475`μs`|48.873`μs` `0.82%`|49.303`μs` `1.71%`|bench_shape_base.Block2D.time_block2d((32, 32), 'uint8', (2, 2))|
| 471 |63.464`μs`|64.540`μs` `1.69%`|63.935`μs` `0.74%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 1, 'd')|
| 472 |470.680`μs`|478.635`μs` `1.69%`|472.700`μs` `0.43%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 1, 'd')|
| 473 |1.013`μs`|1.014`μs` `0.09%`|1.030`μs` `1.69%`|bench_overrides.ArrayFunction.time_mock_concatenate_numpy|
| 474 |3.825`ms`|3.829`ms` `0.10%`|3.890`ms` `1.69%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'float16')|
| 475 |280.069`μs`|280.868`μs` `0.28%`|284.772`μs` `1.68%`|bench_lib.Nan.time_nanpercentile(200, 0)|
| 476 |929.517`ns`|945.072`ns` `1.67%`|931.659`ns` `0.23%`|bench_scalar.ScalarMath.time_multiplication('int32')|
| 477 |67.610`μs`|68.310`μs` `1.04%`|68.732`μs` `1.66%`|bench_ma.UFunc.time_scalar_1d(True, False, 10)|
| 478 |13.458`μs`|13.681`μs` `1.66%`|13.564`μs` `0.78%`|bench_scalar.ScalarMath.time_addition_pyint('complex64')|
| 479 |1.365`μs`|1.388`μs` `1.65%`|1.366`μs` `0.03%`|bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray(1)|
| 480 |569.319`μs`|572.728`μs` `0.60%`|578.644`μs` `1.64%`|bench_core.PackBits.time_packbits_axis0(<class 'bool'>)|
| 481 |1.010`μs`|1.026`μs` `1.63%`|1.011`μs` `0.07%`|bench_scalar.ScalarMath.time_multiplication('longfloat')|
| 482 |40.030`μs`|40.681`μs` `1.62%`|40.273`μs` `0.61%`|bench_function_base.Sort.time_argsort('heap', 'int16', ('uniform',))|
| 483 |128.602`μs`|130.682`μs` `1.62%`|130.489`μs` `1.47%`|bench_ma.UFunc.time_2d(True, True, 100)|
| 484 |64.575`μs`|65.615`μs` `1.61%`|65.366`μs` `1.23%`|bench_ma.UFunc.time_1d(False, True, 100)|
| 485 |53.056`μs`|53.728`μs` `1.27%`|53.907`μs` `1.60%`|bench_shape_base.Block2D.time_block2d((32, 32), 'uint16', (2, 2))|
| 486 |18.184`μs`|18.476`μs` `1.60%`|18.248`μs` `0.35%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'numpy.int16'>)|
| 487 |72.935`μs`|74.101`μs` `1.60%`|74.035`μs` `1.51%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'numpy.int16'>)|
| 488 |1.860`ms`|1.890`ms` `1.60%`|1.886`ms` `1.37%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 1, 'd')|
| 489 |58.558`μs`|59.480`μs` `1.57%`|59.122`μs` `0.96%`|bench_ma.UFunc.time_2d(False, True, 100)|
| 490 |76.875`μs`|78.085`μs` `1.57%`|77.597`μs` `0.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 2, 'd')|
| 491 |35.978`μs`|36.181`μs` `0.56%`|36.545`μs` `1.57%`|bench_ma.UFunc.time_scalar(True, False, 10)|
| 492 |139.416`μs`|141.596`μs` `1.56%`|140.501`μs` `0.78%`|bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'bool'>)|
| 493 |509.966`μs`|517.940`μs` `1.56%`|512.070`μs` `0.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 4, 'd')|
| 494 |66.562`μs`|67.596`μs` `1.55%`|67.176`μs` `0.92%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 2, 'd')|
| 495 |2.567`ms`|2.581`ms` `0.56%`|2.606`ms` `1.54%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'numpy.int8'>)|
| 496 |907.898`ns`|912.936`ns` `0.55%`|921.842`ns` `1.54%`|bench_scalar.ScalarMath.time_multiplication('complex64')|
| 497 |850.818`μs`|863.865`μs` `1.53%`|853.365`μs` `0.30%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 4, 'd')|
| 498 |98.349`μs`|99.281`μs` `0.95%`|99.849`μs` `1.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 2, 'd')|
| 499 |190.379`μs`|192.885`μs` `1.32%`|193.277`μs` `1.52%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 4, 'd')|
| 500 |165.632`μs`|168.153`μs` `1.52%`|167.502`μs` `1.13%`|bench_shape_base.Block2D.time_block2d((128, 128), 'uint8', (4, 4))|
| 501 |262.629`μs`|266.608`μs` `1.52%`|264.352`μs` `0.66%`|bench_function_base.Sort.time_sort('quick', 'int64', ('sorted_block', 1000))|
| 502 |1.117`ms`|1.127`ms` `0.94%`|1.134`ms` `1.51%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 2, 'f')|
| 503 |1.695`μs`|1.721`μs` `1.50%`|1.715`μs` `1.13%`|bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'numpy.int64'>)|
| 504 |2.620`ms`|2.659`ms` `1.49%`|2.650`ms` `1.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 1, 'd')|
| 505 |53.584`μs`|54.379`μs` `1.48%`|54.159`μs` `1.07%`|bench_lib.Nan.time_nanargmin(200, 90.0)|
| 506 |107.158`μs`|108.737`μs` `1.47%`|107.876`μs` `0.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 4, 'd')|
| 507 |122.557`μs`|124.363`μs` `1.47%`|124.233`μs` `1.37%`|bench_shape_base.Block2D.time_block2d((32, 32), 'uint8', (4, 4))|
| 508 |26.259`ms`|26.641`ms` `1.45%`|26.373`ms` `0.43%`|bench_linalg.Eindot.time_matmul_trans_at_a|
| 509 |2.000`ms`|2.029`ms` `1.44%`|2.029`ms` `1.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 2, 'f')|
| 510 |9.163`ms`|9.294`ms` `1.43%`|9.239`ms` `0.83%`|bench_linalg.Eindot.time_matmul_trans_a_at|
| 511 |19.646`μs`|19.710`μs` `0.32%`|19.927`μs` `1.43%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'numpy.int64'>)|
| 512 |411.700`μs`|413.462`μs` `0.43%`|417.578`μs` `1.43%`|bench_random.Random.time_rng('binomial 10 0.5')|
| 513 |11.599`μs`|11.690`μs` `0.78%`|11.764`μs` `1.42%`|bench_io.Copy.time_strided_copy('int16')|
| 514 |20.035`μs`|20.076`μs` `0.21%`|20.314`μs` `1.39%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'numpy.int32'>)|
| 515 |31.223`μs`|31.229`μs` `0.02%`|31.656`μs` `1.39%`|bench_lib.Unique.time_unique(200, 0)|
| 516 |118.909`μs`|120.305`μs` `1.17%`|120.523`μs` `1.36%`|bench_shape_base.Block2D.time_block2d((16, 16), 'uint16', (4, 4))|
| 517 |14.413`μs`|14.510`μs` `0.67%`|14.609`μs` `1.36%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'bool'>)|
| 518 |939.018`μs`|951.691`μs` `1.35%`|949.418`μs` `1.11%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint8'>, 95])|
| 519 |1.634`μs`|1.635`μs` `0.05%`|1.656`μs` `1.34%`|bench_indexing.IndexingStructured0D.time_array_all|
| 520 |105.682`ms`|106.868`ms` `1.12%`|107.077`ms` `1.32%`|bench_records.Records.time_fromarrays_wo_dtype|
| 521 |83.339`μs`|83.884`μs` `0.65%`|84.437`μs` `1.32%`|bench_linalg.Linalg.time_op('norm', 'int32')|
| 522 |54.360`μs`|54.582`μs` `0.41%`|55.075`μs` `1.32%`|bench_ma.UFunc.time_1d(True, True, 10)|
| 523 |1.144`ms`|1.159`ms` `1.31%`|1.154`ms` `0.90%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 1, 'd')|
| 524 |611.579`μs`|617.311`μs` `0.94%`|619.534`μs` `1.30%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 4, 'f')|
| 525 |916.764`ns`|920.635`ns` `0.42%`|928.522`ns` `1.28%`|bench_scalar.ScalarMath.time_addition('float32')|
| 526 |2.223`ms`|2.242`ms` `0.84%`|2.251`ms` `1.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 4, 'f')|
| 527 |1.051`ms`|1.065`ms` `1.27%`|1.060`ms` `0.81%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 2, 'd')|
| 528 |18.540`μs`|18.774`μs` `1.26%`|18.686`μs` `0.79%`|bench_reduce.MinMax.time_max(<class 'numpy.float64'>)|
| 529 |21.572`μs`|21.598`μs` `0.12%`|21.840`μs` `1.24%`|bench_ma.UFunc.time_scalar(True, True, 1000)|
| 530 |916.650`ns`|924.980`ns` `0.91%`|927.989`ns` `1.24%`|bench_scalar.ScalarMath.time_addition('int32')|
| 531 |648.887`μs`|656.819`μs` `1.22%`|649.631`μs` `0.11%`|bench_ufunc.UFunc.time_ufunc_types('spacing')|
| 532 |48.334`μs`|48.922`μs` `1.22%`|48.661`μs` `0.68%`|bench_shape_base.Block2D.time_block2d((16, 16), 'uint32', (2, 2))|
| 533 |96.761`ms`|97.920`ms` `1.20%`|97.144`ms` `0.40%`|bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'str'>)|
| 534 |213.533`μs`|216.084`μs` `1.19%`|214.104`μs` `0.27%`|bench_linalg.Linalg.time_op('norm', 'complex256')|
| 535 |2.621`μs`|2.647`μs` `0.97%`|2.653`μs` `1.19%`|bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'numpy.int8'>)|
| 536 |1.518`ms`|1.536`ms` `1.18%`|1.521`ms` `0.15%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'numpy.int32'>)|
| 537 |3.858`μs`|3.903`μs` `1.18%`|3.870`μs` `0.31%`|bench_core.PackBits.time_packbits(<class 'bool'>)|
| 538 |270.096`μs`|270.350`μs` `0.09%`|273.259`μs` `1.17%`|bench_linalg.Eindot.time_matmul_d_matmul_b_c|
| 539 |912.233`ns`|921.957`ns` `1.07%`|922.877`ns` `1.17%`|bench_scalar.ScalarMath.time_addition('int64')|
| 540 |1.031`μs`|1.043`μs` `1.16%`|1.032`μs` `0.05%`|bench_scalar.ScalarMath.time_abs('float64')|
| 541 |54.917`μs`|55.268`μs` `0.64%`|55.551`μs` `1.16%`|bench_ma.MA.time_masked_array_l100|
| 542 |3.907`ms`|3.914`ms` `0.16%`|3.952`ms` `1.14%`|bench_function_base.Median.time_tall|
| 543 |14.732`ms`|14.812`ms` `0.54%`|14.900`ms` `1.14%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int32', 100000)|
| 544 |141.256`μs`|142.860`μs` `1.14%`|142.085`μs` `0.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 1, 'd')|
| 545 |22.647`ms`|22.773`ms` `0.55%`|22.903`ms` `1.13%`|bench_ufunc.UFunc.time_ufunc_types('matmul')|
| 546 |4.133`μs`|4.135`μs` `0.05%`|4.179`μs` `1.12%`|bench_core.PackBits.time_packbits_little(<class 'bool'>)|
| 547 |1.096`μs`|1.106`μs` `0.96%`|1.108`μs` `1.11%`|bench_overrides.ArrayFunction.time_mock_broadcast_to_duck|
| 548 |36.204`μs`|36.604`μs` `1.11%`|36.328`μs` `0.34%`|bench_ma.UFunc.time_scalar(True, False, 100)|
| 549 |51.451`μs`|52.019`μs` `1.10%`|51.491`μs` `0.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 2, 'f')|
| 550 |36.366`μs`|36.446`μs` `0.22%`|36.767`μs` `1.10%`|bench_ma.UFunc.time_scalar(False, True, 100)|
| 551 |2.843`ms`|2.852`ms` `0.30%`|2.875`ms` `1.10%`|bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'str'>)|
| 552 |564.066`μs`|570.255`μs` `1.10%`|567.450`μs` `0.60%`|bench_ufunc.UFunc.time_ufunc_types('logical_or')|
| 553 |76.607`μs`|77.444`μs` `1.09%`|76.773`μs` `0.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 2, 'd')|
| 554 |79.162`μs`|79.691`μs` `0.67%`|80.012`μs` `1.07%`|bench_lib.Nan.time_nanmean(200, 50.0)|
| 555 |90.180`μs`|91.140`μs` `1.06%`|90.505`μs` `0.36%`|bench_function_base.Sort.time_sort('quick', 'int16', ('reversed',))|
| 556 |67.127`μs`|67.829`μs` `1.05%`|67.725`μs` `0.89%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 4, 'f')|
| 557 |2.627`ms`|2.639`ms` `0.46%`|2.654`ms` `1.03%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 1, 'd')|
| 558 |108.682`μs`|109.789`μs` `1.02%`|108.787`μs` `0.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 4, 'd')|
| 559 |158.702`μs`|159.413`μs` `0.45%`|160.299`μs` `1.01%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 1, 'd')|
| 560 |3.698`μs`|3.735`μs` `1.00%`|3.701`μs` `0.06%`|bench_itemselection.PutMask.time_sparse(False, 'float32')|
| 561 |140.259`μs`|140.526`μs` `0.19%`|141.657`μs` `1.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 4, 'f')|
| 562 |14.378`μs`|14.450`μs` `0.50%`|14.521`μs` `0.99%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'float32')|
| 563 |1.654`μs`|1.666`μs` `0.77%`|1.670`μs` `0.99%`|bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'numpy.int32'>)|
| 564 |2.567`μs`|2.583`μs` `0.59%`|2.593`μs` `0.99%`|bench_array_coercion.ArrayCoercionSmall.time_array_subok(array([5]))|
| 565 |71.910`μs`|72.310`μs` `0.56%`|72.605`μs` `0.97%`|bench_ma.UFunc.time_scalar_1d(True, False, 100)|
| 566 |2.008`ms`|2.027`ms` `0.95%`|2.027`ms` `0.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 4, 'd')|
| 567 |5.023`μs`|5.071`μs` `0.95%`|5.038`μs` `0.30%`|bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'numpy.int32'>)|
| 568 |21.632`μs`|21.807`μs` `0.81%`|21.835`μs` `0.94%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'complex128')|
| 569 |54.886`μs`|55.016`μs` `0.24%`|55.398`μs` `0.93%`|bench_shape_base.Block.time_block_simple_column_wise(10)|
| 570 |1.069`ms`|1.079`ms` `0.93%`|1.075`ms` `0.51%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 2, 'f')|
| 571 |786.403`μs`|793.686`μs` `0.93%`|789.972`μs` `0.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 1, 'd')|
| 572 |89.319`μs`|90.138`μs` `0.92%`|89.641`μs` `0.36%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 1, 'f')|
| 573 |210.906`μs`|211.424`μs` `0.25%`|212.816`μs` `0.91%`|bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'numpy.int8'>)|
| 574 |91.166`μs`|91.963`μs` `0.87%`|91.333`μs` `0.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 2, 'f')|
| 575 |66.518`μs`|66.853`μs` `0.50%`|67.088`μs` `0.86%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 4, 'f')|
| 576 |1.139`ms`|1.149`ms` `0.85%`|1.142`ms` `0.29%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 1, 'd')|
| 577 |326.346`μs`|329.124`μs` `0.85%`|328.068`μs` `0.53%`|bench_function_base.Sort.time_sort('quick', 'int16', ('sorted_block', 100))|
| 578 |1.601`ms`|1.610`ms` `0.57%`|1.614`ms` `0.85%`|bench_io.LoadtxtUseColsCSV.time_loadtxt_usecols_csv([1, 3])|
| 579 |19.301`μs`|19.458`μs` `0.82%`|19.463`μs` `0.84%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'numpy.int32'>)|
| 580 |62.905`μs`|63.018`μs` `0.18%`|63.432`μs` `0.84%`|bench_function_base.Sort.time_argsort('merge', 'float64', ('sorted_block', 1000))|
| 581 |2.016`ms`|2.020`ms` `0.16%`|2.033`ms` `0.84%`|bench_ufunc.UFunc.time_ufunc_types('arctan2')|
| 582 |795.424`μs`|796.931`μs` `0.19%`|802.046`μs` `0.83%`|bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'numpy.int32'>)|
| 583 |43.750`μs`|44.052`μs` `0.69%`|44.111`μs` `0.83%`|bench_function_base.Sort.time_argsort('heap', 'float64', ('uniform',))|
| 584 |15.038`μs`|15.162`μs` `0.82%`|15.147`μs` `0.72%`|bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'numpy.int64'>)|
| 585 |64.103`μs`|64.628`μs` `0.82%`|64.450`μs` `0.54%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 4, 'f')|
| 586 |847.263`μs`|854.133`μs` `0.81%`|848.931`μs` `0.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 1, 'f')|
| 587 |1.202`ms`|1.205`ms` `0.23%`|1.212`ms` `0.80%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 1, 'd')|
| 588 |40.961`μs`|41.286`μs` `0.80%`|41.117`μs` `0.38%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float64', 100)|
| 589 |182.565`μs`|184.016`μs` `0.80%`|183.649`μs` `0.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 4, 'd')|
| 590 |33.032`μs`|33.215`μs` `0.55%`|33.295`μs` `0.79%`|bench_random.Random.time_rng('uniform')|
| 591 |77.276`μs`|77.889`μs` `0.79%`|77.504`μs` `0.30%`|bench_ma.MA.time_masked_array_l100_t100|
| 592 |3.226`ms`|3.240`ms` `0.43%`|3.251`ms` `0.79%`|bench_io.LoadtxtReadUint64Integers.time_read_uint64_neg_values(10000)|
| 593 |108.819`μs`|109.671`μs` `0.78%`|109.081`μs` `0.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 4, 'd')|
| 594 |38.758`μs`|39.061`μs` `0.78%`|39.051`μs` `0.76%`|bench_function_base.Sort.time_sort('heap', 'float64', ('uniform',))|
| 595 |35.176`μs`|35.449`μs` `0.78%`|35.390`μs` `0.61%`|bench_function_base.Sort.time_sort('merge', 'int16', ('random',))|
| 596 |53.086`μs`|53.496`μs` `0.77%`|53.218`μs` `0.25%`|bench_ufunc.CustomInplace.time_char_or|
| 597 |102.685`ms`|102.959`ms` `0.27%`|103.473`ms` `0.77%`|bench_core.CorrConv.time_convolve(100000, 1000, 'same')|
| 598 |60.214`μs`|60.625`μs` `0.68%`|60.673`μs` `0.76%`|bench_shape_base.Block2D.time_block2d((64, 64), 'uint8', (2, 2))|
| 599 |9.232`ms`|9.247`ms` `0.16%`|9.301`ms` `0.75%`|bench_core.CorrConv.time_correlate(1000, 10000, 'valid')|
| 600 |117.986`ms`|118.124`ms` `0.12%`|118.867`ms` `0.75%`|bench_import.Import.time_fft|
| 601 |477.127`μs`|480.570`μs` `0.72%`|478.255`μs` `0.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 2, 'd')|
| 602 |5.681`μs`|5.691`μs` `0.17%`|5.721`μs` `0.72%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype(range(0, 3))|
| 603 |645.193`μs`|645.819`μs` `0.10%`|649.756`μs` `0.71%`|bench_function_base.Sort.time_sort('heap', 'int64', ('sorted_block', 100))|
| 604 |1.678`μs`|1.690`μs` `0.70%`|1.690`μs` `0.67%`|bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'numpy.int16'>)|
| 605 |2.340`ms`|2.346`ms` `0.25%`|2.357`ms` `0.69%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 4, 'f')|
| 606 |115.560`μs`|115.590`μs` `0.03%`|116.334`μs` `0.67%`|bench_core.UnpackBits.time_unpackbits_axis1_little|
| 607 |191.937`μs`|192.426`μs` `0.25%`|193.221`μs` `0.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 2, 'd')|
| 608 |269.454`μs`|271.192`μs` `0.65%`|270.128`μs` `0.25%`|bench_lib.Nan.time_nanquantile(200, 0.1)|
| 609 |35.845`μs`|36.073`μs` `0.64%`|35.979`μs` `0.37%`|bench_lib.Nan.time_nansum(200, 90.0)|
| 610 |619.570`μs`|622.756`μs` `0.51%`|623.329`μs` `0.61%`|bench_ufunc.UFunc.time_ufunc_types('logaddexp')|
| 611 |7.310`μs`|7.326`μs` `0.22%`|7.354`μs` `0.59%`|bench_scalar.ScalarMath.time_addition_pyint('longfloat')|
| 612 |16.791`μs`|16.807`μs` `0.10%`|16.888`μs` `0.58%`|bench_indexing.ScalarIndexing.time_assign(0)|
| 613 |35.390`μs`|35.461`μs` `0.20%`|35.589`μs` `0.56%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 1, 'f')|
| 614 |805.880`μs`|810.315`μs` `0.55%`|805.931`μs` `0.01%`|bench_indexing.Indexing.time_op('indexes_rand_', 'I', '')|
| 615 |1.443`μs`|1.450`μs` `0.52%`|1.449`μs` `0.43%`|bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs(array([5]))|
| 616 |407.923`μs`|409.984`μs` `0.51%`|409.485`μs` `0.38%`|bench_function_base.Sort.time_sort('quick', 'int64', ('random',))|
| 617 |27.214`μs`|27.350`μs` `0.50%`|27.269`μs` `0.20%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int32', 100)|
| 618 |5.053`ms`|5.078`ms` `0.50%`|5.056`ms` `0.06%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('object', 10000)|
| 619 |23.030`μs`|23.144`μs` `0.50%`|23.095`μs` `0.29%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint64'>, 8)|
| 620 |58.047`μs`|58.331`μs` `0.49%`|58.265`μs` `0.38%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 4, 'f')|
| 621 |158.206`μs`|158.944`μs` `0.47%`|158.619`μs` `0.26%`|bench_lib.Nan.time_nanvar(200, 90.0)|
| 622 |9.136`ms`|9.145`ms` `0.10%`|9.178`ms` `0.46%`|bench_linalg.Eindot.time_dot_trans_a_at|
| 623 |9.710`μs`|9.750`μs` `0.41%`|9.754`μs` `0.46%`|bench_function_base.Sort.time_sort('merge', 'int16', ('ordered',))|
| 624 |78.862`μs`|79.190`μs` `0.42%`|79.208`μs` `0.44%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'numpy.int32'>)|
| 625 |15.266`μs`|15.332`μs` `0.43%`|15.321`μs` `0.36%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float32', 10)|
| 626 |20.013`μs`|20.098`μs` `0.42%`|20.053`μs` `0.20%`|bench_function_base.Sort.time_argsort('merge', 'float64', ('ordered',))|
| 627 |49.099`μs`|49.300`μs` `0.41%`|49.272`μs` `0.35%`|bench_ufunc_strides.AVX_UFunc_log.time_log(2, 'f')|
| 628 |627.300`μs`|628.359`μs` `0.17%`|629.859`μs` `0.41%`|bench_function_base.Select.time_select_larger|
| 629 |3.795`μs`|3.810`μs` `0.40%`|3.809`μs` `0.36%`|bench_itemselection.PutMask.time_dense(True, 'int64')|
| 630 |389.644`μs`|391.004`μs` `0.35%`|391.041`μs` `0.36%`|bench_function_base.Sort.time_argsort('quick', 'int16', ('sorted_block', 100))|
| 631 |958.439`μs`|958.736`μs` `0.03%`|961.645`μs` `0.33%`|bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'str'>)|
| 632 |193.120`ms`|193.716`ms` `0.31%`|193.148`ms` `0.01%`|bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'str'>)|
| 633 |126.156`μs`|126.543`μs` `0.31%`|126.274`μs` `0.09%`|bench_function_base.Sort.time_argsort('quick', 'float64', ('uniform',))|
| 634 |66.423`μs`|66.478`μs` `0.08%`|66.613`μs` `0.29%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('str', 10)|
| 635 |263.169`μs`|263.844`μs` `0.26%`|263.490`μs` `0.12%`|bench_core.CorrConv.time_convolve(100000, 10, 'full')|
| 636 |1.715`ms`|1.719`ms` `0.24%`|1.719`ms` `0.25%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 2, 'd')|
| 637 |45.492`μs`|45.553`μs` `0.13%`|45.599`μs` `0.24%`|bench_shape_base.Block2D.time_block2d((16, 16), 'uint16', (2, 2))|
| 638 |9.485`ms`|9.505`ms` `0.21%`|9.487`ms` `0.01%`|bench_linalg.Eindot.time_matmul_trans_a_atc|
| 639 |2.244`ms`|2.248`ms` `0.18%`|2.244`ms` `0.02%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 1, 'f')|
| 640 |95.454`ms`|95.574`ms` `0.13%`|95.561`ms` `0.11%`|bench_io.LoadtxtCSVSkipRows.time_skiprows_csv(10000)|
| 641 |607.817`μs`|608.035`μs` `0.04%`|608.329`μs` `0.08%`|bench_function_base.Sort.time_argsort('heap', 'int64', ('sorted_block', 1000))|
| 642 |2.232`ms`|2.233`ms` `0.07%`|2.233`ms` `0.04%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 4, 'f')|
| 643 |1.364`ms`|434.724`μs` `-68.13%`|440.224`μs` `-67.73%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 1, 'f')|
| 644 |590.861`μs`|254.708`μs` `-56.89%`|255.383`μs` `-56.78%`|bench_core.CorrConv.time_correlate(100000, 10, 'full')|
| 645 |2.161`ms`|1.007`ms` `-53.41%`|1.014`ms` `-53.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 1, 'f')|
| 646 |213.893`μs`|101.115`μs` `-52.73%`|101.154`μs` `-52.71%`|bench_lib.Nan.time_nanmin(200000, 0.1)|
| 647 |921.544`μs`|439.704`μs` `-52.29%`|441.564`μs` `-52.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 2, 'f')|
| 648 |210.770`μs`|102.161`μs` `-51.53%`|102.244`μs` `-51.49%`|bench_lib.Nan.time_nanmin(200000, 90.0)|
| 649 |202.617`μs`|100.631`μs` `-50.33%`|100.802`μs` `-50.25%`|bench_lib.Nan.time_nanmin(200000, 0)|
| 650 |1.715`ms`|882.258`μs` `-48.57%`|884.931`μs` `-48.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 1, 'd')|
| 651 |1.998`ms`|1.092`ms` `-45.35%`|1.105`ms` `-44.68%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 1, 'f')|
| 652 |936.097`μs`|521.437`μs` `-44.30%`|527.222`μs` `-43.68%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 4, 'd')|
| 653 |2.028`ms`|1.133`ms` `-44.12%`|1.157`ms` `-42.95%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 4, 'f')|
| 654 |2.995`ms`|1.691`ms` `-43.54%`|2.998`ms` `0.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 1, 'f')|
| 655 |2.192`ms`|1.254`ms` `-42.80%`|1.257`ms` `-42.62%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 4, 'd')|
| 656 |3.048`ms`|1.760`ms` `-42.27%`|3.099`ms` `1.68%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 4, 'f')|
| 657 |2.106`ms`|1.256`ms` `-40.34%`|1.283`ms` `-39.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 4, 'f')|
| 658 |561.286`ms`|339.985`ms` `-39.43%`|406.848`ms` `-27.52%`|bench_app.LaplaceInplace.time_it('inplace')|
| 659 |2.944`ms`|1.805`ms` `-38.69%`|3.003`ms` `2.02%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 4, 'd')|
| 660 |3.048`ms`|2.009`ms` `-34.08%`|2.012`ms` `-33.97%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 2, 'd')|
| 661 |2.976`ms`|1.987`ms` `-33.24%`|2.010`ms` `-32.47%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 2, 'd')|
| 662 |131.512`μs`|89.696`μs` `-31.80%`|93.309`μs` `-29.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 1, 'f')|
| 663 |3.793`ms`|2.706`ms` `-28.66%`|2.714`ms` `-28.46%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 1, 'd')|
| 664 |588.057`μs`|439.129`μs` `-25.33%`|439.678`μs` `-25.23%`|bench_core.CorrConv.time_correlate(50, 10000, 'full')|
| 665 |10.735`ms`|8.101`ms` `-24.54%`|8.147`ms` `-24.11%`|bench_ufunc.UFunc.time_ufunc_types('expm1')|
| 666 |2.368`ms`|1.807`ms` `-23.66%`|1.819`ms` `-23.17%`|bench_ufunc.UFunc.time_ufunc_types('cbrt')|
| 667 |535.928`μs`|413.677`μs` `-22.81%`|416.446`μs` `-22.29%`|bench_core.CorrConv.time_convolve(50, 10000, 'same')|
| 668 |4.576`ms`|3.574`ms` `-21.90%`|3.606`ms` `-21.19%`|bench_ufunc.UFunc.time_ufunc_types('log10')|
| 669 |320.470`μs`|265.603`μs` `-17.12%`|283.935`μs` `-11.40%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint32'>, 2047])|
| 670 |321.935`μs`|267.926`μs` `-16.78%`|289.272`μs` `-10.15%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint32'>, 1535])|
| 671 |1.287`ms`|1.079`ms` `-16.13%`|1.100`ms` `-14.48%`|bench_ufunc.UFunc.time_ufunc_types('divide')|
| 672 |5.799`ms`|4.911`ms` `-15.32%`|4.917`ms` `-15.21%`|bench_ufunc.UFunc.time_ufunc_types('exp2')|
| 673 |6.789`ms`|5.776`ms` `-14.92%`|5.895`ms` `-13.17%`|bench_ufunc.UFunc.time_ufunc_types('tanh')|
| 674 |12.678`ms`|10.786`ms` `-14.92%`|11.016`ms` `-13.11%`|bench_ufunc.UFunc.time_ufunc_types('float_power')|
| 675 |269.925`μs`|229.719`μs` `-14.90%`|232.144`μs` `-14.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 4, 'd')|
| 676 |7.915`ms`|6.830`ms` `-13.71%`|6.835`ms` `-13.65%`|bench_ufunc.UFunc.time_ufunc_types('sinh')|
| 677 |172.887`μs`|150.688`μs` `-12.84%`|154.406`μs` `-10.69%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 4, 'f')|
| 678 |206.709`μs`|180.259`μs` `-12.80%`|193.893`μs` `-6.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 4, 'd')|
| 679 |152.338`μs`|132.900`μs` `-12.76%`|134.765`μs` `-11.54%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 4, 'd')|
| 680 |4.622`ms`|4.044`ms` `-12.51%`|4.686`ms` `1.37%`|bench_io.Copy.time_memcpy_large_out_of_place('complex64')|
| 681 |73.223`μs`|64.574`μs` `-11.81%`|65.317`μs` `-10.80%`|bench_ma.UFunc.time_1d(False, True, 10)|
| 682 |337.784`μs`|298.558`μs` `-11.61%`|330.614`μs` `-2.12%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint64'>, 2047])|
| 683 |163.006`μs`|145.064`μs` `-11.01%`|149.612`μs` `-8.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 2, 'd')|
| 684 |337.524`μs`|301.614`μs` `-10.64%`|345.744`μs` `2.44%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint64'>, 1024])|
| 685 |171.600`μs`|154.427`μs` `-10.01%`|159.577`μs` `-7.01%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 2, 'd')|
| 686 |33.151`μs`|29.912`μs` `-9.77%`|30.072`μs` `-9.29%`|bench_lib.Nan.time_nancumprod(200, 0.1)|
| 687 |2.772`ms`|2.515`ms` `-9.28%`|2.921`ms` `5.37%`|bench_lib.Nan.time_nanquantile(200000, 0)|
| 688 |48.975`μs`|44.699`μs` `-8.73%`|45.274`μs` `-7.56%`|bench_linalg.Einsum.time_einsum_noncon_contig_contig(<class 'numpy.float64'>)|
| 689 |844.801`μs`|771.936`μs` `-8.63%`|806.777`μs` `-4.50%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint64'>, 95])|
| 690 |201.319`μs`|184.359`μs` `-8.42%`|186.487`μs` `-7.37%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 2, 'd')|
| 691 |206.898`μs`|189.541`μs` `-8.39%`|198.736`μs` `-3.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 4, 'd')|
| 692 |3.185`ms`|2.921`ms` `-8.32%`|2.969`ms` `-6.79%`|bench_lib.Nan.time_nanmedian(200000, 0)|
| 693 |158.418`μs`|145.268`μs` `-8.30%`|162.821`μs` `2.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 4, 'f')|
| 694 |3.199`ms`|2.948`ms` `-7.86%`|3.142`ms` `-1.80%`|bench_lib.Nan.time_nanquantile(200000, 0.1)|
| 695 |31.476`μs`|29.126`μs` `-7.47%`|29.439`μs` `-6.47%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'complex128')|
| 696 |15.547`μs`|14.418`μs` `-7.27%`|14.542`μs` `-6.47%`|bench_core.CorrConv.time_convolve(50, 100, 'full')|
| 697 |3.403`ms`|3.157`ms` `-7.23%`|3.163`ms` `-7.06%`|bench_lib.Nan.time_nanpercentile(200000, 0)|
| 698 |65.468`μs`|60.907`μs` `-6.97%`|61.062`μs` `-6.73%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 2, 'f')|
| 699 |2.677`μs`|2.493`μs` `-6.89%`|2.543`μs` `-5.02%`|bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), subok=True, where=True))|
| 700 |509.828`μs`|475.073`μs` `-6.82%`|488.331`μs` `-4.22%`|bench_ufunc.UFunc.time_ufunc_types('ceil')|
| 701 |3.923`μs`|3.664`μs` `-6.61%`|3.740`μs` `-4.68%`|bench_itemselection.PutMask.time_dense(True, 'float32')|
| 702 |2.225`ms`|2.078`ms` `-6.59%`|2.186`ms` `-1.72%`|bench_lib.Nan.time_nanstd(200000, 2.0)|
| 703 |20.052`μs`|18.748`μs` `-6.50%`|18.855`μs` `-5.97%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'float64')|
| 704 |82.238`μs`|76.910`μs` `-6.48%`|78.557`μs` `-4.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 1, 'd')|
| 705 |1.541`ms`|1.441`ms` `-6.48%`|1.486`ms` `-3.52%`|bench_core.Core.time_tril_indices_500|
| 706 |105.074`μs`|98.380`μs` `-6.37%`|99.013`μs` `-5.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 2, 'd')|
| 707 |1.606`ms`|1.504`ms` `-6.36%`|1.681`ms` `4.62%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint32'>, 1024])|
| 708 |291.443`μs`|272.949`μs` `-6.35%`|292.457`μs` `0.35%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint16'>, 2047])|
| 709 |344.456`μs`|322.621`μs` `-6.34%`|330.791`μs` `-3.97%`|bench_indexing.Indexing.time_op('indexes_', 'I', '=1')|
| 710 |6.313`μs`|5.920`μs` `-6.22%`|6.028`μs` `-4.51%`|bench_io.Copy.time_strided_assign('float32')|
| 711 |147.312`μs`|138.205`μs` `-6.18%`|142.304`μs` `-3.40%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 1, 'd')|
| 712 |1.135`ms`|1.066`ms` `-6.03%`|1.082`ms` `-4.61%`|bench_ufunc.UFunc.time_ufunc_types('true_divide')|
| 713 |783.086`μs`|735.936`μs` `-6.02%`|801.400`μs` `2.34%`|bench_ufunc.UFunc.time_ufunc_types('sign')|
| 714 |3.943`μs`|3.711`μs` `-5.90%`|3.725`μs` `-5.55%`|bench_itemselection.PutMask.time_dense(True, 'int16')|
| 715 |2.840`μs`|2.674`μs` `-5.83%`|2.784`μs` `-1.97%`|bench_ufunc.Custom.time_or_bool|
| 716 |160.453`μs`|151.356`μs` `-5.67%`|156.581`μs` `-2.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 2, 'd')|
| 717 |48.326`μs`|45.593`μs` `-5.65%`|47.176`μs` `-2.38%`|bench_ma.Concatenate.time_it('unmasked', 2)|
| 718 |85.499`μs`|80.665`μs` `-5.65%`|85.580`μs` `0.09%`|bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'numpy.int16'>)|
| 719 |30.114`μs`|28.413`μs` `-5.65%`|28.675`μs` `-4.78%`|bench_function_base.Sort.time_sort('heap', 'int16', ('uniform',))|
| 720 |1.339`ms`|1.264`ms` `-5.64%`|1.319`ms` `-1.51%`|bench_random.Shuffle.time_100000|
| 721 |3.763`μs`|3.551`μs` `-5.63%`|3.558`μs` `-5.45%`|bench_itemselection.PutMask.time_sparse(True, 'int64')|
| 722 |324.728`μs`|306.621`μs` `-5.58%`|316.281`μs` `-2.60%`|bench_random.RNG.time_32bit('numpy')|
| 723 |157.177`μs`|148.533`μs` `-5.50%`|166.069`μs` `5.66%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 4, 'f')|
| 724 |568.353`μs`|537.205`μs` `-5.48%`|550.610`μs` `-3.12%`|bench_ufunc.UFunc.time_ufunc_types('equal')|
| 725 |5.411`ms`|5.115`ms` `-5.48%`|5.190`ms` `-4.08%`|bench_lib.Nan.time_nanpercentile(200000, 50.0)|
| 726 |1.759`ms`|1.664`ms` `-5.39%`|1.687`ms` `-4.06%`|bench_core.Indices.time_indices|
| 727 |65.557`μs`|62.072`μs` `-5.31%`|62.717`μs` `-4.33%`|bench_core.PackBits.time_packbits_little(<class 'numpy.uint64'>)|
| 728 |6.818`μs`|6.458`μs` `-5.29%`|6.472`μs` `-5.08%`|bench_io.Copy.time_cont_assign('float64')|
| 729 |444.052`μs`|420.689`μs` `-5.26%`|440.104`μs` `-0.89%`|bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'numpy.int32'>)|
| 730 |129.334`μs`|122.546`μs` `-5.25%`|125.215`μs` `-3.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 4, 'd')|
| 731 |735.052`μs`|696.707`μs` `-5.22%`|746.540`μs` `1.56%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint8'>, 64])|
| 732 |14.414`ms`|13.665`ms` `-5.20%`|13.851`ms` `-3.91%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('float64'), 30000)|
| 733 |13.999`μs`|13.277`μs` `-5.16%`|13.366`μs` `-4.52%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'complex128')|
| 734 |56.045`μs`|53.157`μs` `-5.15%`|53.234`μs` `-5.02%`|bench_shape_base.Block2D.time_block2d((16, 16), 'uint64', (2, 2))|
| 735 |156.666`μs`|148.652`μs` `-5.12%`|154.426`μs` `-1.43%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 4, 'f')|
| 736 |360.630`μs`|342.245`μs` `-5.10%`|350.390`μs` `-2.84%`|bench_function_base.Sort.time_argsort('quick', 'float64', ('sorted_block', 1000))|
| 737 |2.775`ms`|2.634`ms` `-5.07%`|2.790`ms` `0.53%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'numpy.int16'>)|
| 738 |1.099`ms`|1.043`ms` `-5.05%`|1.132`ms` `3.04%`|bench_random.RNG.time_normal_zig('PCG64')|
| 739 |243.212`μs`|230.980`μs` `-5.03%`|279.003`μs` `14.72%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint16'>, 95])|
| 740 |52.478`μs`|49.839`μs` `-5.03%`|51.788`μs` `-1.32%`|bench_ma.UFunc.time_scalar_1d(False, False, 100)|
| 741 |113.478`μs`|107.807`μs` `-5.00%`|109.020`μs` `-3.93%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 4, 'd')|
| 742 |2.755`ms`|2.618`ms` `-4.97%`|2.658`ms` `-3.50%`|bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint64', (2, 2))|
| 743 |13.581`μs`|12.912`μs` `-4.93%`|12.930`μs` `-4.79%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'longfloat')|
| 744 |78.348`μs`|74.547`μs` `-4.85%`|76.021`μs` `-2.97%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 4, 'f')|
| 745 |3.188`ms`|3.034`ms` `-4.83%`|3.284`ms` `2.99%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'numpy.int32'>)|
| 746 |31.783`μs`|30.259`μs` `-4.79%`|31.321`μs` `-1.45%`|bench_lib.Nan.time_nancumsum(200, 0.1)|
| 747 |155.431`μs`|147.987`μs` `-4.79%`|167.476`μs` `7.75%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 4, 'f')|
| 748 |104.867`μs`|99.883`μs` `-4.75%`|102.229`μs` `-2.52%`|bench_lib.Nan.time_nanmax(200000, 2.0)|
| 749 |689.388`μs`|656.787`μs` `-4.73%`|662.212`μs` `-3.94%`|bench_ufunc.UFunc.time_ufunc_types('conjugate')|
| 750 |7.685`μs`|7.322`μs` `-4.72%`|7.355`μs` `-4.29%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'float16')|
| 751 |1.601`ms`|1.526`ms` `-4.69%`|1.558`ms` `-2.72%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'numpy.int32'>)|
| 752 |34.344`μs`|32.742`μs` `-4.66%`|33.203`μs` `-3.32%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 1, 'F')|
| 753 |5.318`μs`|5.071`μs` `-4.65%`|5.814`μs` `9.32%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'float16')|
| 754 |10.127`μs`|9.658`μs` `-4.63%`|9.795`μs` `-3.29%`|bench_ufunc.CustomScalar.time_less_than_scalar2(<class 'numpy.float32'>)|
| 755 |783.249`μs`|747.974`μs` `-4.50%`|757.538`μs` `-3.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 4, 'd')|
| 756 |7.538`ms`|7.199`ms` `-4.49%`|7.390`ms` `-1.96%`|bench_io.Copy.time_memcpy_large_out_of_place('complex128')|
| 757 |81.204`μs`|77.611`μs` `-4.42%`|79.789`μs` `-1.74%`|bench_ma.UFunc.time_scalar_1d(False, True, 100)|
| 758 |165.047`μs`|157.748`μs` `-4.42%`|160.954`μs` `-2.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 1, 'd')|
| 759 |64.454`μs`|61.608`μs` `-4.42%`|66.277`μs` `2.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 2, 'f')|
| 760 |156.886`μs`|149.976`μs` `-4.40%`|155.295`μs` `-1.01%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 4, 'f')|
| 761 |417.952`μs`|399.619`μs` `-4.39%`|407.304`μs` `-2.55%`|bench_ma.Concatenate.time_it('unmasked', 100)|
| 762 |817.361`μs`|781.650`μs` `-4.37%`|803.079`μs` `-1.75%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'int16')|
| 763 |19.719`μs`|18.860`μs` `-4.36%`|18.887`μs` `-4.22%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'int64')|
| 764 |517.487`μs`|494.982`μs` `-4.35%`|504.164`μs` `-2.57%`|bench_ufunc.UFunc.time_ufunc_types('fabs')|
| 765 |6.018`ms`|5.758`ms` `-4.31%`|6.235`ms` `3.61%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'numpy.int64'>)|
| 766 |142.545`ms`|136.428`ms` `-4.29%`|138.558`ms` `-2.80%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('float64'), 300000)|
| 767 |821.208`μs`|786.007`μs` `-4.29%`|825.293`μs` `0.50%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'bool'>)|
| 768 |54.929`μs`|52.593`μs` `-4.25%`|53.814`μs` `-2.03%`|bench_lib.Nan.time_nanargmax(200, 0.1)|
| 769 |7.642`μs`|7.319`μs` `-4.23%`|7.383`μs` `-3.39%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'int32')|
| 770 |534.808`μs`|512.391`μs` `-4.19%`|568.892`μs` `6.37%`|bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'numpy.int64'>)|
| 771 |1.050`μs`|1.007`μs` `-4.17%`|1.026`μs` `-2.28%`|bench_scalar.ScalarMath.time_addition('complex256')|
| 772 |259.076`μs`|248.394`μs` `-4.12%`|255.015`μs` `-1.57%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'float32')|
| 773 |1.861`ms`|1.784`ms` `-4.10%`|1.879`ms` `0.98%`|bench_shape_base.Block.time_block_complicated(100)|
| 774 |79.378`μs`|76.129`μs` `-4.09%`|77.396`μs` `-2.50%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 4, 'f')|
| 775 |2.572`ms`|2.467`ms` `-4.08%`|2.506`ms` `-2.57%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'numpy.int8'>)|
| 776 |3.067`ms`|2.943`ms` `-4.04%`|3.278`ms` `6.91%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'numpy.int32'>)|
| 777 |320.673`μs`|307.760`μs` `-4.03%`|313.215`μs` `-2.33%`|bench_ufunc.CustomInplace.time_int_or_temp|
| 778 |21.129`μs`|20.285`μs` `-3.99%`|21.365`μs` `1.11%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 4, 'F')|
| 779 |452.838`μs`|434.784`μs` `-3.99%`|441.389`μs` `-2.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 2, 'f')|
| 780 |517.919`μs`|497.368`μs` `-3.97%`|501.505`μs` `-3.17%`|bench_ufunc.UFunc.time_ufunc_types('deg2rad')|
| 781 |9.817`μs`|9.428`μs` `-3.97%`|9.500`μs` `-3.23%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'int32')|
| 782 |1.032`ms`|991.426`μs` `-3.96%`|1.025`ms` `-0.73%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 4, 'd')|
| 783 |1.059`ms`|1.018`ms` `-3.96%`|1.073`ms` `1.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 4, 'd')|
| 784 |1.425`ms`|1.369`ms` `-3.93%`|1.431`ms` `0.43%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('float64'), 3000)|
| 785 |44.003`μs`|42.281`μs` `-3.91%`|46.290`μs` `5.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 1, 'f')|
| 786 |1.259`ms`|1.210`ms` `-3.90%`|1.216`ms` `-3.43%`|bench_lib.Nan.time_nanprod(200000, 0)|
| 787 |10.370`μs`|9.967`μs` `-3.89%`|10.156`μs` `-2.06%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int16'>, 43)|
| 788 |6.647`μs`|6.390`μs` `-3.87%`|6.454`μs` `-2.90%`|bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs(range(0, 3))|
| 789 |228.549`μs`|219.715`μs` `-3.87%`|222.635`μs` `-2.59%`|bench_shape_base.Block2D.time_block2d((256, 256), 'uint8', (4, 4))|
| 790 |15.536`μs`|14.939`μs` `-3.84%`|14.986`μs` `-3.54%`|bench_function_base.Sort.time_argsort('merge', 'int64', ('ordered',))|
| 791 |42.950`μs`|41.304`μs` `-3.83%`|41.734`μs` `-2.83%`|bench_io.CopyTo.time_copyto_sparse|
| 792 |3.961`ms`|3.810`ms` `-3.82%`|3.873`ms` `-2.21%`|bench_ufunc.UFunc.time_ufunc_types('arctanh')|
| 793 |11.027`μs`|10.608`μs` `-3.80%`|10.663`μs` `-3.30%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint8'>, 43)|
| 794 |576.379`μs`|554.505`μs` `-3.80%`|559.058`μs` `-3.01%`|bench_ufunc.UFunc.time_ufunc_types('not_equal')|
| 795 |4.194`ms`|4.036`ms` `-3.77%`|4.479`ms` `6.80%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'numpy.int64'>)|
| 796 |2.366`μs`|2.277`μs` `-3.77%`|2.331`μs` `-1.48%`|bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.)))|
| 797 |115.274`μs`|110.934`μs` `-3.77%`|112.761`μs` `-2.18%`|bench_function_base.Sort.time_argsort('merge', 'int16', ('sorted_block', 100))|
| 798 |2.345`ms`|2.257`ms` `-3.75%`|2.280`ms` `-2.75%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('complex128'), 3000)|
| 799 |2.141`ms`|2.061`ms` `-3.74%`|2.099`ms` `-1.97%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 4, 'f')|
| 800 |101.367`μs`|97.639`μs` `-3.68%`|100.174`μs` `-1.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 2, 'd')|
| 801 |10.948`μs`|10.546`μs` `-3.68%`|10.834`μs` `-1.04%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'float16')|
| 802 |35.175`μs`|33.884`μs` `-3.67%`|34.449`μs` `-2.06%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 1, 'f')|
| 803 |2.824`μs`|2.721`μs` `-3.66%`|2.729`μs` `-3.38%`|bench_array_coercion.ArrayCoercionSmall.time_array([1])|
| 804 |170.552`μs`|164.316`μs` `-3.66%`|178.150`μs` `4.46%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 4, 'd')|
| 805 |3.174`ms`|3.058`ms` `-3.65%`|3.129`ms` `-1.41%`|bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint64', (4, 4))|
| 806 |4.471`μs`|4.309`μs` `-3.64%`|4.523`μs` `1.14%`|bench_core.CorrConv.time_correlate(50, 10, 'full')|
| 807 |20.647`μs`|19.899`μs` `-3.62%`|25.235`μs` `22.22%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 2, 'D')|
| 808 |103.993`μs`|100.247`μs` `-3.60%`|100.715`μs` `-3.15%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 2, 'd')|
| 809 |234.357`ms`|226.013`ms` `-3.56%`|231.968`ms` `-1.02%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('complex128'), 300000)|
| 810 |15.262`μs`|14.720`μs` `-3.55%`|14.763`μs` `-3.27%`|bench_function_base.Sort.time_argsort('merge', 'int16', ('ordered',))|
| 811 |56.417`μs`|54.424`μs` `-3.53%`|57.162`μs` `1.32%`|bench_scalar.ScalarMath.time_power_of_two('int16')|
| 812 |35.963`μs`|34.694`μs` `-3.53%`|35.799`μs` `-0.46%`|bench_lib.Nan.time_nanprod(200, 0)|
| 813 |33.362`μs`|32.206`μs` `-3.46%`|32.876`μs` `-1.46%`|bench_shape_base.Block.time_block_simple_column_wise(1)|
| 814 |13.479`μs`|13.014`μs` `-3.45%`|13.106`μs` `-2.77%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'float64')|
| 815 |3.372`μs`|3.256`μs` `-3.45%`|3.340`μs` `-0.94%`|bench_ufunc.Scalar.time_add_scalar_conv_complex|
| 816 |4.400`μs`|4.250`μs` `-3.42%`|4.364`μs` `-0.82%`|bench_core.CorrConv.time_correlate(50, 10, 'valid')|
| 817 |599.246`μs`|578.811`μs` `-3.41%`|580.447`μs` `-3.14%`|bench_shape_base.Block.time_block_simple_column_wise(100)|
| 818 |499.347`μs`|482.345`μs` `-3.40%`|483.744`μs` `-3.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 1, 'f')|
| 819 |512.464`μs`|495.055`μs` `-3.40%`|504.641`μs` `-1.53%`|bench_ufunc.UFunc.time_ufunc_types('rad2deg')|
| 820 |1.816`μs`|1.754`μs` `-3.37%`|1.775`μs` `-2.24%`|bench_core.Core.time_arange_100|
| 821 |897.392`μs`|867.466`μs` `-3.33%`|891.463`μs` `-0.66%`|bench_ufunc.UFunc.time_ufunc_types('minimum')|
| 822 |321.824`μs`|311.109`μs` `-3.33%`|315.336`μs` `-2.02%`|bench_shape_base.Block.time_block_simple_row_wise(100)|
| 823 |36.151`μs`|34.948`μs` `-3.33%`|36.198`μs` `0.13%`|bench_lib.Nan.time_nansum(200, 0.1)|
| 824 |55.605`μs`|53.759`μs` `-3.32%`|59.095`μs` `6.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 1, 'd')|
| 825 |1.179`ms`|1.140`ms` `-3.28%`|1.174`ms` `-0.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 4, 'f')|
| 826 |86.194`μs`|83.392`μs` `-3.25%`|88.185`μs` `2.31%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 1, 'd')|
| 827 |3.824`ms`|3.701`ms` `-3.23%`|3.734`ms` `-2.35%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'numpy.int8'>)|
| 828 |123.843`ms`|119.858`ms` `-3.22%`|124.368`ms` `0.42%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('bool'), 30000)|
| 829 |17.197`μs`|16.644`μs` `-3.21%`|17.067`μs` `-0.76%`|bench_ufunc.CustomScalar.time_add_scalar2(<class 'numpy.float64'>)|
| 830 |143.284`μs`|138.720`μs` `-3.18%`|141.285`μs` `-1.39%`|bench_linalg.Linalg.time_op('norm', 'complex128')|
| 831 |546.649`μs`|529.242`μs` `-3.18%`|542.672`μs` `-0.73%`|bench_shape_base.Block2D.time_block2d((512, 512), 'uint16', (2, 2))|
| 832 |130.750`μs`|126.648`μs` `-3.14%`|129.966`μs` `-0.60%`|bench_shape_base.Block.time_block_complicated(10)|
| 833 |171.020`μs`|165.673`μs` `-3.13%`|172.766`μs` `1.02%`|bench_random.Permutation.time_permutation_int|
| 834 |13.611`μs`|13.186`μs` `-3.12%`|13.600`μs` `-0.08%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'complex64')|
| 835 |310.939`μs`|301.230`μs` `-3.12%`|306.776`μs` `-1.34%`|bench_shape_base.Block2D.time_block2d((256, 256), 'uint32', (2, 2))|
| 836 |2.561`μs`|2.481`μs` `-3.10%`|2.535`μs` `-1.01%`|bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype(1)|
| 837 |336.609`μs`|326.194`μs` `-3.09%`|341.148`μs` `1.35%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint32'>, 2047])|
| 838 |62.724`μs`|60.793`μs` `-3.08%`|69.981`μs` `11.57%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'numpy.int8'>)|
| 839 |1.228`ms`|1.190`ms` `-3.05%`|1.314`ms` `7.00%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint16'>, 1024])|
| 840 |303.452`μs`|294.205`μs` `-3.05%`|298.516`μs` `-1.63%`|bench_lib.Nan.time_nanpercentile(200, 90.0)|
| 841 |164.117`μs`|159.134`μs` `-3.04%`|162.566`μs` `-0.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 4, 'd')|
| 842 |21.638`μs`|20.981`μs` `-3.04%`|21.282`μs` `-1.65%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'longfloat')|
| 843 |187.808`μs`|182.125`μs` `-3.03%`|249.311`μs` `32.75%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 4, 'd')|
| 844 |35.188`μs`|34.140`μs` `-2.98%`|34.674`μs` `-1.46%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 1, 'f')|
| 845 |1.236`ms`|1.199`ms` `-2.96%`|1.278`ms` `3.38%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 1, 'd')|
| 846 |5.782`μs`|5.612`μs` `-2.94%`|5.656`μs` `-2.17%`|bench_array_coercion.ArrayCoercionSmall.time_array_no_copy(range(0, 3))|
| 847 |126.825`μs`|123.098`μs` `-2.94%`|135.408`μs` `6.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 4, 'd')|
| 848 |4.007`ms`|3.890`ms` `-2.93%`|3.952`ms` `-1.37%`|bench_core.Temporaries.time_large|
| 849 |82.039`μs`|79.649`μs` `-2.91%`|80.965`μs` `-1.31%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 1, 'd')|
| 850 |1.461`ms`|1.419`ms` `-2.88%`|1.419`ms` `-2.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 2, 'd')|
| 851 |2.313`ms`|2.247`ms` `-2.86%`|2.288`ms` `-1.10%`|bench_lib.Nan.time_nanprod(200000, 50.0)|
| 852 |335.415`μs`|325.867`μs` `-2.85%`|332.261`μs` `-0.94%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint64'>, 1535])|
| 853 |64.652`μs`|62.825`μs` `-2.83%`|62.990`μs` `-2.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 2, 'd')|
| 854 |1.585`ms`|1.540`ms` `-2.80%`|1.555`ms` `-1.88%`|bench_lib.Nan.time_nansum(200000, 90.0)|
| 855 |10.362`μs`|10.071`μs` `-2.80%`|10.251`μs` `-1.07%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int16'>, 8)|
| 856 |13.868`μs`|13.480`μs` `-2.80%`|13.540`μs` `-2.37%`|bench_function_base.Sort.time_sort('merge', 'int64', ('uniform',))|
| 857 |82.490`μs`|80.186`μs` `-2.79%`|81.041`μs` `-1.76%`|bench_ufunc.Custom.time_nonzero|
| 858 |282.582`μs`|274.705`μs` `-2.79%`|284.674`μs` `0.74%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint32'>, 2047])|
| 859 |19.231`μs`|18.698`μs` `-2.77%`|18.886`μs` `-1.79%`|bench_io.CopyTo.time_copyto|
| 860 |37.867`μs`|36.818`μs` `-2.77%`|37.039`μs` `-2.19%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'complex256')|
| 861 |37.792`μs`|36.749`μs` `-2.76%`|36.953`μs` `-2.22%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'complex256')|
| 862 |30.693`μs`|29.850`μs` `-2.75%`|30.022`μs` `-2.19%`|bench_lib.Nan.time_nancumprod(200, 2.0)|
| 863 |2.249`μs`|2.188`μs` `-2.72%`|2.226`μs` `-1.00%`|bench_indexing.IndexingStructured0D.time_array_slice|
| 864 |83.502`μs`|81.241`μs` `-2.71%`|82.017`μs` `-1.78%`|bench_shape_base.Block.time_block_complicated(1)|
| 865 |146.565`μs`|142.600`μs` `-2.71%`|147.315`μs` `0.51%`|bench_shape_base.Block2D.time_block2d((32, 32), 'uint64', (4, 4))|
| 866 |36.773`μs`|35.779`μs` `-2.70%`|36.104`μs` `-1.82%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'complex256')|
| 867 |2.812`μs`|2.737`μs` `-2.68%`|2.754`μs` `-2.05%`|bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'numpy.int16'>)|
| 868 |1.127`ms`|1.097`ms` `-2.68%`|1.106`ms` `-1.84%`|bench_shape_base.Block2D.time_block2d((512, 512), 'uint32', (4, 4))|
| 869 |10.049`μs`|9.781`μs` `-2.68%`|10.480`μs` `4.28%`|bench_reduce.ArgMax.time_argmax(<class 'bool'>)|
| 870 |9.748`μs`|9.488`μs` `-2.67%`|9.645`μs` `-1.06%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'float64')|
| 871 |4.137`μs`|4.027`μs` `-2.66%`|4.059`μs` `-1.89%`|bench_array_coercion.ArrayCoercionSmall.time_array(range(0, 3))|
| 872 |23.156`ms`|22.541`ms` `-2.65%`|22.918`ms` `-1.03%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('complex128'), 30000)|
| 873 |2.318`ms`|2.257`ms` `-2.65%`|2.294`ms` `-1.02%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 1, 'd')|
| 874 |1.986`μs`|1.934`μs` `-2.64%`|2.116`μs` `6.53%`|bench_io.Copy.time_cont_assign('int8')|
| 875 |2.360`μs`|2.298`μs` `-2.64%`|2.384`μs` `1.00%`|bench_ufunc.Custom.time_not_bool|
| 876 |97.917`μs`|95.330`μs` `-2.64%`|101.649`μs` `3.81%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 4, 'f')|
| 877 |2.119`ms`|2.063`ms` `-2.63%`|2.103`ms` `-0.73%`|bench_shape_base.Block2D.time_block2d((512, 512), 'uint64', (2, 2))|
| 878 |489.827`μs`|477.004`μs` `-2.62%`|483.027`μs` `-1.39%`|bench_ufunc.UFunc.time_ufunc_types('trunc')|
| 879 |26.261`μs`|25.577`μs` `-2.60%`|25.721`μs` `-2.05%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'bool'>)|
| 880 |178.587`μs`|173.940`μs` `-2.60%`|188.682`μs` `5.65%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 4, 'd')|
| 881 |164.656`μs`|160.383`μs` `-2.60%`|177.137`μs` `7.58%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 4, 'd')|
| 882 |63.960`μs`|62.307`μs` `-2.58%`|64.208`μs` `0.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 2, 'd')|
| 883 |1.968`ms`|1.918`ms` `-2.57%`|1.936`ms` `-1.66%`|bench_lib.Nan.time_nanvar(200000, 0)|
| 884 |1.050`ms`|1.024`ms` `-2.53%`|1.054`ms` `0.32%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 1, 'd')|
| 885 |170.408`μs`|166.095`μs` `-2.53%`|169.033`μs` `-0.81%`|bench_lib.Nan.time_nanstd(200, 2.0)|
| 886 |507.100`μs`|494.277`μs` `-2.53%`|504.527`μs` `-0.51%`|bench_ma.Concatenate.time_it('masked', 100)|
| 887 |544.747`μs`|530.979`μs` `-2.53%`|537.949`μs` `-1.25%`|bench_shape_base.Block2D.time_block2d((256, 256), 'uint64', (2, 2))|
| 888 |265.494`μs`|258.788`μs` `-2.53%`|288.908`μs` `8.82%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint32'>, 1024])|
| 889 |15.680`μs`|15.288`μs` `-2.51%`|15.982`μs` `1.92%`|bench_ma.Indexing.time_1d(False, 2, 1000)|
| 890 |1.011`ms`|986.191`μs` `-2.50%`|1.002`ms` `-0.90%`|bench_shape_base.Block2D.time_block2d((512, 512), 'uint32', (2, 2))|
| 891 |439.279`μs`|428.379`μs` `-2.48%`|434.204`μs` `-1.16%`|bench_ufunc.UFunc.time_ufunc_types('copysign')|
| 892 |3.428`ms`|3.343`ms` `-2.47%`|3.387`ms` `-1.19%`|bench_ufunc.UFunc.time_ufunc_types('log2')|
| 893 |3.560`μs`|3.472`μs` `-2.46%`|3.581`μs` `0.60%`|bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'numpy.int32'>)|
| 894 |192.834`μs`|188.109`μs` `-2.45%`|188.616`μs` `-2.19%`|bench_shape_base.Block2D.time_block2d((256, 256), 'uint16', (2, 2))|
| 895 |15.518`μs`|15.139`μs` `-2.44%`|15.192`μs` `-2.10%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'bool'>)|
| 896 |4.276`ms`|4.172`ms` `-2.44%`|4.381`ms` `2.45%`|bench_io.Copy.time_memcpy_large_out_of_place('float64')|
| 897 |37.247`μs`|36.339`μs` `-2.44%`|36.425`μs` `-2.21%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'complex256')|
| 898 |440.739`μs`|430.025`μs` `-2.43%`|454.067`μs` `3.02%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint64'>, 1535])|
| 899 |605.234`μs`|590.672`μs` `-2.41%`|603.700`μs` `-0.25%`|bench_ufunc.UFunc.time_ufunc_types('logical_xor')|
| 900 |3.117`μs`|3.042`μs` `-2.40%`|3.061`μs` `-1.77%`|bench_ufunc.Scalar.time_add_scalar_conv|
| 901 |15.308`μs`|14.940`μs` `-2.40%`|15.502`μs` `1.27%`|bench_ma.Indexing.time_1d(False, 1, 1000)|
| 902 |164.623`μs`|160.680`μs` `-2.40%`|163.734`μs` `-0.54%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 4, 'd')|
| 903 |159.279`μs`|155.472`μs` `-2.39%`|158.892`μs` `-0.24%`|bench_lib.Nan.time_nanvar(200, 0.1)|
| 904 |11.893`ms`|11.609`ms` `-2.39%`|11.641`ms` `-2.12%`|bench_reduce.AddReduce.time_axis_1|
| 905 |1.328`ms`|1.296`ms` `-2.39%`|1.312`ms` `-1.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 4, 'd')|
| 906 |928.143`μs`|906.008`μs` `-2.38%`|913.342`μs` `-1.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 2, 'f')|
| 907 |763.764`μs`|745.650`μs` `-2.37%`|748.936`μs` `-1.94%`|bench_ufunc.UFunc.time_ufunc_types('square')|
| 908 |440.050`μs`|429.704`μs` `-2.35%`|499.796`μs` `13.58%`|bench_random.RNG.time_32bit('Philox')|
| 909 |2.633`ms`|2.571`ms` `-2.35%`|2.574`ms` `-2.23%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 4, 'd')|
| 910 |1.017`ms`|993.384`μs` `-2.34%`|1.005`ms` `-1.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 4, 'd')|
| 911 |165.880`μs`|162.009`μs` `-2.33%`|164.541`μs` `-0.81%`|bench_shape_base.Block2D.time_block2d((64, 64), 'uint32', (4, 4))|
| 912 |131.309`μs`|128.273`μs` `-2.31%`|131.513`μs` `0.16%`|bench_shape_base.Block2D.time_block2d((256, 256), 'uint8', (2, 2))|
| 913 |459.517`μs`|448.900`μs` `-2.31%`|449.113`μs` `-2.26%`|bench_function_base.Sort.time_sort('merge', 'int64', ('random',))|
| 914 |59.146`μs`|57.784`μs` `-2.30%`|59.333`μs` `0.32%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('object', 100)|
| 915 |143.803`μs`|140.495`μs` `-2.30%`|146.366`μs` `1.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 2, 'f')|
| 916 |1.028`ms`|1.005`ms` `-2.28%`|1.012`ms` `-1.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 1, 'd')|
| 917 |36.853`μs`|36.014`μs` `-2.28%`|37.622`μs` `2.09%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'bool'>)|
| 918 |36.994`μs`|36.153`μs` `-2.27%`|36.985`μs` `-0.02%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'complex256')|
| 919 |582.678`μs`|569.584`μs` `-2.25%`|589.874`μs` `1.24%`|bench_ufunc.UFunc.time_ufunc_types('less_equal')|
| 920 |124.204`μs`|121.415`μs` `-2.25%`|124.294`μs` `0.07%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 4, 'd')|
| 921 |1.807`μs`|1.766`μs` `-2.24%`|1.776`μs` `-1.71%`|bench_array_coercion.ArrayCoercionSmall.time_array_no_copy(array([5]))|
| 922 |2.268`ms`|2.217`ms` `-2.24%`|2.250`ms` `-0.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 1, 'f')|
| 923 |683.888`μs`|668.600`μs` `-2.24%`|672.663`μs` `-1.64%`|bench_ufunc.UFunc.time_ufunc_types('conj')|
| 924 |1.583`ms`|1.548`ms` `-2.23%`|1.633`ms` `3.16%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 2, 'd')|
| 925 |294.641`μs`|288.092`μs` `-2.22%`|295.121`μs` `0.16%`|bench_lib.Nan.time_nanquantile(200, 90.0)|
| 926 |581.983`μs`|569.058`μs` `-2.22%`|580.711`μs` `-0.22%`|bench_ufunc.UFunc.time_ufunc_types('greater_equal')|
| 927 |647.137`ns`|632.926`ns` `-2.20%`|638.890`ns` `-1.27%`|bench_ufunc.UFunc.time_ufunc_types('isnat')|
| 928 |101.110`μs`|98.890`μs` `-2.20%`|102.637`μs` `1.51%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 2, 'd')|
| 929 |3.607`ms`|3.529`ms` `-2.19%`|3.551`ms` `-1.56%`|bench_lib.Nan.time_nanpercentile(200000, 90.0)|
| 930 |1.046`ms`|1.023`ms` `-2.18%`|1.026`ms` `-1.91%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 1, 'f')|
| 931 |1.636`ms`|1.601`ms` `-2.17%`|1.614`ms` `-1.38%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 4, 'd')|
| 932 |654.825`μs`|640.662`μs` `-2.16%`|648.725`μs` `-0.93%`|bench_shape_base.Block2D.time_block2d((512, 512), 'uint16', (4, 4))|
| 933 |65.570`μs`|64.161`μs` `-2.15%`|71.761`μs` `9.44%`|bench_ma.UFunc.time_1d(True, False, 10)|
| 934 |1.310`μs`|1.282`μs` `-2.15%`|1.337`μs` `2.05%`|bench_overrides.ArrayFunction.time_mock_concatenate_mixed|
| 935 |248.221`μs`|242.907`μs` `-2.14%`|271.349`μs` `9.32%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint16'>, 95])|
| 936 |1.475`ms`|1.444`ms` `-2.14%`|1.680`ms` `13.89%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 1, 'd')|
| 937 |2.608`ms`|2.552`ms` `-2.14%`|2.668`ms` `2.30%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'longfloat')|
| 938 |1.467`ms`|1.436`ms` `-2.14%`|2.444`ms` `66.60%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 4, 'f')|
| 939 |588.102`μs`|575.611`μs` `-2.12%`|579.755`μs` `-1.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 2, 'f')|
| 940 |181.488`μs`|177.635`μs` `-2.12%`|178.510`μs` `-1.64%`|bench_ufunc.UFunc.time_ufunc_types('isnan')|
| 941 |4.063`μs`|3.977`μs` `-2.12%`|4.010`μs` `-1.32%`|bench_itemselection.PutMask.time_dense(False, 'int16')|
| 942 |503.542`μs`|492.891`μs` `-2.12%`|497.100`μs` `-1.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 2, 'f')|
| 943 |162.422`μs`|158.988`μs` `-2.11%`|183.839`μs` `13.19%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 4, 'd')|
| 944 |4.059`μs`|3.973`μs` `-2.11%`|3.996`μs` `-1.56%`|bench_itemselection.PutMask.time_dense(False, 'float32')|
| 945 |3.582`μs`|3.506`μs` `-2.11%`|3.560`μs` `-0.61%`|bench_itemselection.PutMask.time_sparse(True, 'complex64')|
| 946 |617.717`μs`|604.859`μs` `-2.08%`|605.311`μs` `-2.01%`|bench_function_base.Sort.time_sort('heap', 'float64', ('sorted_block', 1000))|
| 947 |2.487`μs`|2.436`μs` `-2.08%`|2.467`μs` `-0.83%`|bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), subok=True))|
| 948 |42.898`μs`|42.011`μs` `-2.07%`|42.449`μs` `-1.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 2, 'f')|
| 949 |4.038`μs`|3.954`μs` `-2.07%`|3.993`μs` `-1.10%`|bench_itemselection.PutMask.time_sparse(False, 'int16')|
| 950 |150.670`μs`|147.556`μs` `-2.07%`|153.333`μs` `1.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 2, 'f')|
| 951 |65.603`μs`|64.249`μs` `-2.06%`|64.287`μs` `-2.01%`|bench_scalar.ScalarMath.time_power_of_two('complex64')|
| 952 |6.656`μs`|6.520`μs` `-2.05%`|6.550`μs` `-1.60%`|bench_itemselection.PutMask.time_dense(False, 'complex256')|
| 953 |111.478`μs`|109.194`μs` `-2.05%`|109.300`μs` `-1.95%`|bench_function_base.Sort.time_sort('quick', 'float64', ('uniform',))|
| 954 |795.086`μs`|778.829`μs` `-2.04%`|789.257`μs` `-0.73%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 2, 'd')|
| 955 |9.932`μs`|9.729`μs` `-2.04%`|9.846`μs` `-0.86%`|bench_core.CorrConv.time_convolve(50, 10, 'valid')|
| 956 |74.477`μs`|72.957`μs` `-2.04%`|75.114`μs` `0.86%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 4, 'f')|
| 957 |4.195`ms`|4.110`ms` `-2.02%`|4.233`ms` `0.91%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'numpy.int64'>)|
| 958 |442.146`ms`|433.200`ms` `-2.02%`|436.983`ms` `-1.17%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('int64'), 30000)|
| 959 |15.778`μs`|15.460`μs` `-2.02%`|22.530`μs` `42.79%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 1, 'D')|
| 960 |13.594`μs`|13.322`μs` `-2.00%`|13.374`μs` `-1.62%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 2, 'D')|
| 961 |1.213`ms`|1.189`ms` `-2.00%`|1.199`ms` `-1.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 1, 'f')|
| 962 |54.237`μs`|53.153`μs` `-2.00%`|54.390`μs` `0.28%`|bench_lib.Nan.time_nanargmax(200, 2.0)|
| 963 |36.631`μs`|35.900`μs` `-2.00%`|36.616`μs` `-0.04%`|bench_indexing.ScalarIndexing.time_index(2)|
| 964 |408.108`μs`|399.962`μs` `-2.00%`|412.134`μs` `0.99%`|bench_shape_base.Block2D.time_block2d((256, 256), 'uint32', (4, 4))|
| 965 |45.029`μs`|44.131`μs` `-1.99%`|44.441`μs` `-1.30%`|bench_shape_base.Block2D.time_block2d((16, 16), 'uint8', (2, 2))|
| 966 |43.349`ms`|42.487`ms` `-1.99%`|43.443`ms` `0.22%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('int64'), 3000)|
| 967 |4.017`μs`|3.937`μs` `-1.99%`|3.965`μs` `-1.28%`|bench_indexing.IndexingStructured0D.time_scalar_slice|
| 968 |11.770`μs`|11.537`μs` `-1.98%`|11.649`μs` `-1.03%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint16'>, 8)|
| 969 |2.350`ms`|2.304`ms` `-1.96%`|2.319`ms` `-1.33%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 2, 'd')|
| 970 |692.646`μs`|679.073`μs` `-1.96%`|741.007`μs` `6.98%`|bench_ufunc.UFunc.time_ufunc_types('nextafter')|
| 971 |286.646`μs`|281.030`μs` `-1.96%`|293.447`μs` `2.37%`|bench_shape_base.Block2D.time_block2d((256, 256), 'uint16', (4, 4))|
| 972 |164.626`μs`|161.402`μs` `-1.96%`|162.328`μs` `-1.40%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 4, 'd')|
| 973 |17.855`μs`|17.506`μs` `-1.96%`|32.230`μs` `80.51%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 2, 'F')|
| 974 |1.411`ms`|1.383`ms` `-1.94%`|2.221`ms` `57.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 4, 'd')|
| 975 |2.519`μs`|2.470`μs` `-1.94%`|2.534`μs` `0.58%`|bench_array_coercion.ArrayCoercionSmall.time_array_subok(1)|
| 976 |662.212`μs`|649.381`μs` `-1.94%`|697.319`μs` `5.30%`|bench_ma.Concatenate.time_it('unmasked+masked', 100)|
| 977 |259.364`μs`|254.360`μs` `-1.93%`|296.142`μs` `14.18%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint16'>, 1024])|
| 978 |1.846`ms`|1.811`ms` `-1.93%`|1.816`ms` `-1.62%`|bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint32', (2, 2))|
| 979 |54.013`μs`|52.974`μs` `-1.92%`|54.193`μs` `0.33%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 1, 'd')|
| 980 |167.584`μs`|164.360`μs` `-1.92%`|164.748`μs` `-1.69%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint8'>, 127])|
| 981 |9.739`μs`|9.552`μs` `-1.91%`|9.788`μs` `0.51%`|bench_reduce.AnyAll.time_all_slow|
| 982 |1.962`ms`|1.924`ms` `-1.91%`|1.954`ms` `-0.41%`|bench_lib.Nan.time_nanstd(200000, 0.1)|
| 983 |35.595`μs`|34.918`μs` `-1.90%`|36.452`μs` `2.41%`|bench_function_base.Sort.time_sort('merge', 'int16', ('sorted_block', 100))|
| 984 |72.097`μs`|70.731`μs` `-1.89%`|71.312`μs` `-1.09%`|bench_function_base.Median.time_even_small|
| 985 |1.153`ms`|1.131`ms` `-1.89%`|1.151`ms` `-0.19%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 4, 'd')|
| 986 |28.787`μs`|28.244`μs` `-1.89%`|28.507`μs` `-0.97%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'bool'>)|
| 987 |2.903`μs`|2.848`μs` `-1.88%`|2.957`μs` `1.85%`|bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype(5)|
| 988 |144.256`μs`|141.539`μs` `-1.88%`|143.035`μs` `-0.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 1, 'd')|
| 989 |835.084`μs`|819.401`μs` `-1.88%`|1.623`ms` `94.40%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 4, 'd')|
| 990 |223.125`μs`|218.935`μs` `-1.88%`|223.911`μs` `0.35%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 4, 'd')|
| 991 |3.966`ms`|3.892`ms` `-1.86%`|4.042`ms` `1.93%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'numpy.int16'>)|
| 992 |5.038`μs`|4.945`μs` `-1.86%`|5.129`μs` `1.79%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'float16')|
| 993 |42.448`μs`|41.663`μs` `-1.85%`|42.482`μs` `0.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 2, 'f')|
| 994 |618.885`μs`|607.450`μs` `-1.85%`|614.200`μs` `-0.76%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 4, 'f')|
| 995 |13.919`μs`|13.664`μs` `-1.84%`|13.694`μs` `-1.62%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'int64')|
| 996 |858.901`μs`|843.175`μs` `-1.83%`|858.047`μs` `-0.10%`|bench_ufunc.UFunc.time_ufunc_types('add')|
| 997 |10.299`μs`|10.112`μs` `-1.82%`|10.121`μs` `-1.73%`|bench_reduce.AnyAll.time_any_slow|
| 998 |63.429`μs`|62.282`μs` `-1.81%`|62.989`μs` `-0.69%`|bench_ufunc.CustomInplace.time_int_or|
| 999 |124.338`μs`|122.096`μs` `-1.80%`|128.796`μs` `3.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 4, 'd')|
| 1000 |1.073`ms`|1.054`ms` `-1.80%`|1.059`ms` `-1.31%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 4, 'f')|
| 1001 |592.923`μs`|582.272`μs` `-1.80%`|582.558`μs` `-1.75%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 1, 'f')|
| 1002 |191.164`μs`|187.734`μs` `-1.79%`|188.850`μs` `-1.21%`|bench_shape_base.Block2D.time_block2d((128, 128), 'uint64', (2, 2))|
| 1003 |200.730`μs`|197.129`μs` `-1.79%`|201.379`μs` `0.32%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'float32')|
| 1004 |4.072`μs`|3.999`μs` `-1.79%`|4.029`μs` `-1.05%`|bench_itemselection.PutMask.time_dense(False, 'int32')|
| 1005 |81.085`μs`|79.634`μs` `-1.79%`|85.743`μs` `5.75%`|bench_ma.UFunc.time_1d(False, True, 1000)|
| 1006 |3.546`ms`|3.483`ms` `-1.79%`|3.510`ms` `-1.03%`|bench_linalg.Linalg.time_op('svd', 'int16')|
| 1007 |95.832`μs`|94.121`μs` `-1.79%`|94.960`μs` `-0.91%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 4, 'd')|
| 1008 |3.607`μs`|3.542`μs` `-1.78%`|3.621`μs` `0.39%`|bench_itemselection.PutMask.time_sparse(True, 'complex256')|
| 1009 |71.615`ms`|70.339`ms` `-1.78%`|74.892`ms` `4.58%`|bench_ma.Concatenate.time_it('ndarray+masked', 2000)|
| 1010 |890.200`μs`|874.383`μs` `-1.78%`|880.675`μs` `-1.07%`|bench_function_base.Sort.time_argsort('heap', 'float64', ('random',))|
| 1011 |3.609`μs`|3.546`μs` `-1.77%`|3.607`μs` `-0.07%`|bench_itemselection.PutMask.time_sparse(True, 'longfloat')|
| 1012 |287.762`μs`|282.697`μs` `-1.76%`|290.319`μs` `0.89%`|bench_lib.Nan.time_nanquantile(200, 2.0)|
| 1013 |171.102`μs`|168.113`μs` `-1.75%`|190.693`μs` `11.45%`|bench_lib.Nan.time_nanstd(200, 50.0)|
| 1014 |64.595`μs`|63.481`μs` `-1.73%`|64.021`μs` `-0.89%`|bench_core.PackBits.time_packbits(<class 'numpy.uint64'>)|
| 1015 |179.488`μs`|176.399`μs` `-1.72%`|177.340`μs` `-1.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 2, 'd')|
| 1016 |957.791`μs`|941.327`μs` `-1.72%`|1.025`ms` `7.05%`|bench_linalg.Einsum.time_einsum_mul(<class 'numpy.float32'>)|
| 1017 |50.038`μs`|49.183`μs` `-1.71%`|49.222`μs` `-1.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 4, 'f')|
| 1018 |1.138`ms`|1.119`ms` `-1.70%`|1.124`ms` `-1.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 4, 'f')|
| 1019 |61.353`μs`|60.312`μs` `-1.70%`|60.465`μs` `-1.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 4, 'f')|
| 1020 |4.105`μs`|4.036`μs` `-1.70%`|4.052`μs` `-1.31%`|bench_array_coercion.ArrayCoercionSmall.time_asarray(range(0, 3))|
| 1021 |275.185`μs`|270.528`μs` `-1.69%`|283.644`μs` `3.07%`|bench_lib.Nan.time_nanquantile(200, 0)|
| 1022 |297.440`μs`|292.450`μs` `-1.68%`|298.134`μs` `0.23%`|bench_lib.Nan.time_nanpercentile(200, 2.0)|
| 1023 |743.728`μs`|731.257`μs` `-1.68%`|755.971`μs` `1.65%`|bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint8', (4, 4))|
| 1024 |88.567`μs`|87.082`μs` `-1.68%`|88.968`μs` `0.45%`|bench_linalg.Linalg.time_op('norm', 'int64')|
| 1025 |495.632`μs`|487.346`μs` `-1.67%`|494.777`μs` `-0.17%`|bench_function_base.Sort.time_sort('heap', 'int16', ('sorted_block', 1000))|
| 1026 |3.570`ms`|3.511`ms` `-1.67%`|3.549`ms` `-0.58%`|bench_ufunc.UFunc.time_ufunc_types('arctan')|
| 1027 |342.684`μs`|336.971`μs` `-1.67%`|364.003`μs` `6.22%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint16'>, 1024])|
| 1028 |36.200`μs`|35.599`μs` `-1.66%`|36.086`μs` `-0.31%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 1, 'f')|
| 1029 |55.523`μs`|54.601`μs` `-1.66%`|61.897`μs` `11.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 2, 'f')|
| 1030 |1.582`ms`|1.556`ms` `-1.66%`|1.564`ms` `-1.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 4, 'd')|
| 1031 |642.950`μs`|632.318`μs` `-1.65%`|641.944`μs` `-0.16%`|bench_shape_base.Block2D.time_block2d((256, 256), 'uint64', (4, 4))|
| 1032 |6.059`ms`|5.959`ms` `-1.65%`|6.238`ms` `2.95%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'numpy.int64'>)|
| 1033 |30.825`μs`|30.318`μs` `-1.64%`|30.567`μs` `-0.84%`|bench_lib.Nan.time_nancumprod(200, 0)|
| 1034 |540.710`μs`|531.855`μs` `-1.64%`|542.216`μs` `0.28%`|bench_random.Random.time_rng('weibull 1')|
| 1035 |54.301`μs`|53.413`μs` `-1.63%`|54.060`μs` `-0.44%`|bench_lib.Nan.time_nanargmin(200, 0)|
| 1036 |422.328`μs`|415.462`μs` `-1.63%`|421.850`μs` `-0.11%`|bench_ma.Concatenate.time_it('ndarray', 100)|
| 1037 |54.918`ms`|54.031`ms` `-1.62%`|56.126`ms` `2.20%`|bench_ma.Concatenate.time_it('ndarray', 2000)|
| 1038 |3.781`μs`|3.720`μs` `-1.61%`|3.755`μs` `-0.67%`|bench_itemselection.PutMask.time_dense(True, 'int32')|
| 1039 |7.823`ms`|7.698`ms` `-1.60%`|7.716`ms` `-1.37%`|bench_linalg.Einsum.time_einsum_noncon_outer(<class 'numpy.float64'>)|
| 1040 |36.733`μs`|36.148`μs` `-1.59%`|36.563`μs` `-0.46%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'complex256')|
| 1041 |621.365`μs`|611.506`μs` `-1.59%`|659.977`μs` `6.21%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint16'>, 95])|
| 1042 |16.279`μs`|16.021`μs` `-1.59%`|16.193`μs` `-0.53%`|bench_function_base.Sort.time_sort('merge', 'float64', ('uniform',))|
| 1043 |39.575`μs`|38.949`μs` `-1.58%`|39.294`μs` `-0.71%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 1, 'd')|
| 1044 |66.620`μs`|65.569`μs` `-1.58%`|66.308`μs` `-0.47%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 4, 'f')|
| 1045 |13.706`μs`|13.491`μs` `-1.56%`|13.784`μs` `0.57%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int32', 10)|
| 1046 |239.693`μs`|235.993`μs` `-1.54%`|248.618`μs` `3.72%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 4, 'd')|
| 1047 |78.581`μs`|77.369`μs` `-1.54%`|77.688`μs` `-1.14%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'numpy.int32'>)|
| 1048 |13.711`μs`|13.500`μs` `-1.54%`|13.606`μs` `-0.76%`|bench_function_base.Sort.time_sort('merge', 'int64', ('ordered',))|
| 1049 |27.224`μs`|26.806`μs` `-1.54%`|26.849`μs` `-1.38%`|bench_indexing.ScalarIndexing.time_assign(1)|
| 1050 |874.600`μs`|861.216`μs` `-1.53%`|869.925`μs` `-0.53%`|bench_ufunc.UFunc.time_ufunc_types('multiply')|
| 1051 |7.406`μs`|7.294`μs` `-1.51%`|7.296`μs` `-1.49%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'int32')|
| 1052 |513.129`μs`|505.430`μs` `-1.50%`|514.605`μs` `0.29%`|bench_function_base.Sort.time_sort('heap', 'int16', ('sorted_block', 10))|
| 1053 |7.267`μs`|7.158`μs` `-1.50%`|7.164`μs` `-1.42%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'float16')|
| 1054 |124.975`μs`|123.102`μs` `-1.50%`|126.523`μs` `1.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 4, 'd')|
| 1055 |13.621`μs`|13.418`μs` `-1.49%`|13.557`μs` `-0.47%`|bench_scalar.ScalarMath.time_addition_pyint('float32')|
| 1056 |915.809`μs`|902.259`μs` `-1.48%`|903.050`μs` `-1.39%`|bench_ufunc.UFunc.time_ufunc_types('fmin')|
| 1057 |4.538`μs`|4.471`μs` `-1.48%`|4.556`μs` `0.39%`|bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs(range(0, 3))|
| 1058 |1.145`ms`|1.128`ms` `-1.47%`|1.159`ms` `1.23%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 4, 'f')|
| 1059 |19.336`μs`|19.052`μs` `-1.47%`|19.203`μs` `-0.69%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'numpy.int16'>)|
| 1060 |34.440`μs`|33.935`μs` `-1.47%`|34.316`μs` `-0.36%`|bench_io.LoadtxtCSVDateTime.time_loadtxt_csv_datetime(20)|
| 1061 |20.756`μs`|20.453`μs` `-1.46%`|20.826`μs` `0.34%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'longfloat')|
| 1062 |66.554`μs`|65.583`μs` `-1.46%`|67.085`μs` `0.80%`|bench_ma.UFunc.time_1d(True, True, 1000)|
| 1063 |49.070`μs`|48.354`μs` `-1.46%`|52.401`μs` `6.79%`|bench_function_base.Sort.time_sort('merge', 'float64', ('sorted_block', 1000))|
| 1064 |78.227`μs`|77.095`μs` `-1.45%`|77.727`μs` `-0.64%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 4, 'f')|
| 1065 |1.062`ms`|1.046`ms` `-1.45%`|1.057`ms` `-0.48%`|bench_ufunc.UFunc.time_ufunc_types('abs')|
| 1066 |9.815`μs`|9.674`μs` `-1.44%`|9.777`μs` `-0.39%`|bench_function_base.Sort.time_sort('merge', 'int16', ('uniform',))|
| 1067 |485.331`μs`|478.345`μs` `-1.44%`|481.150`μs` `-0.86%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 4, 'f')|
| 1068 |4.755`ms`|4.687`ms` `-1.43%`|4.837`ms` `1.73%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'numpy.int32'>)|
| 1069 |1.919`ms`|1.892`ms` `-1.43%`|1.901`ms` `-0.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 2, 'd')|
| 1070 |17.055`μs`|16.812`μs` `-1.43%`|17.658`μs` `3.53%`|bench_ma.Indexing.time_1d(True, 2, 10)|
| 1071 |570.455`μs`|562.400`μs` `-1.41%`|568.200`μs` `-0.40%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'int32')|
| 1072 |977.811`μs`|964.092`μs` `-1.40%`|973.051`μs` `-0.49%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 4, 'f')|
| 1073 |4.089`μs`|4.032`μs` `-1.39%`|4.118`μs` `0.71%`|bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray(range(0, 3))|
| 1074 |279.868`μs`|276.003`μs` `-1.38%`|320.446`μs` `14.50%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint16'>, 1535])|
| 1075 |21.223`μs`|20.931`μs` `-1.38%`|21.485`μs` `1.23%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'complex256')|
| 1076 |459.417`μs`|453.113`μs` `-1.37%`|457.067`μs` `-0.51%`|bench_function_base.Sort.time_argsort('quick', 'float64', ('sorted_block', 100))|
| 1077 |15.655`μs`|15.440`μs` `-1.37%`|15.821`μs` `1.06%`|bench_ma.Indexing.time_0d(False, 2, 10)|
| 1078 |147.022`μs`|145.036`μs` `-1.35%`|145.959`μs` `-0.72%`|bench_shape_base.Block2D.time_block2d((64, 64), 'uint16', (4, 4))|
| 1079 |1.951`ms`|1.925`ms` `-1.35%`|1.931`ms` `-1.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 2, 'd')|
| 1080 |35.664`μs`|35.184`μs` `-1.35%`|35.547`μs` `-0.33%`|bench_lib.Nan.time_nansum(200, 0)|
| 1081 |1.745`μs`|1.722`μs` `-1.34%`|1.763`μs` `0.99%`|bench_ufunc.Scalar.time_add_scalar|
| 1082 |159.818`μs`|157.690`μs` `-1.33%`|160.734`μs` `0.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 4, 'f')|
| 1083 |4.378`μs`|4.319`μs` `-1.33%`|4.443`μs` `1.50%`|bench_itemselection.PutMask.time_dense(False, 'float64')|
| 1084 |3.730`μs`|3.680`μs` `-1.32%`|3.874`μs` `3.87%`|bench_itemselection.PutMask.time_sparse(True, 'float16')|
| 1085 |97.900`μs`|96.616`μs` `-1.31%`|99.599`μs` `1.74%`|bench_shape_base.Block2D.time_block2d((128, 128), 'uint16', (2, 2))|
| 1086 |53.287`μs`|52.591`μs` `-1.31%`|54.348`μs` `1.99%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 1, 'd')|
| 1087 |2.422`ms`|2.391`ms` `-1.30%`|2.703`ms` `11.60%`|bench_io.Copy.time_memcpy_large_out_of_place('float32')|
| 1088 |40.381`μs`|39.861`μs` `-1.29%`|40.272`μs` `-0.27%`|bench_ma.UFunc.time_1d(False, False, 1000)|
| 1089 |13.842`μs`|13.664`μs` `-1.28%`|13.888`μs` `0.34%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int64', 10)|
| 1090 |332.073`μs`|327.821`μs` `-1.28%`|331.459`μs` `-0.18%`|bench_indexing.Indexing.time_op('indexes_rand_', 'I', '=1')|
| 1091 |2.425`ms`|2.394`ms` `-1.28%`|2.555`ms` `5.37%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'bool'>)|
| 1092 |13.526`μs`|13.353`μs` `-1.28%`|13.593`μs` `0.49%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'longfloat')|
| 1093 |526.878`μs`|520.155`μs` `-1.28%`|538.630`μs` `2.23%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint8'>, 95])|
| 1094 |49.420`μs`|48.790`μs` `-1.28%`|50.669`μs` `2.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 2, 'f')|
| 1095 |939.185`μs`|927.259`μs` `-1.27%`|927.342`μs` `-1.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 1, 'f')|
| 1096 |2.839`ms`|2.803`ms` `-1.27%`|2.859`ms` `0.70%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float32', 10000)|
| 1097 |21.471`μs`|21.199`μs` `-1.27%`|21.256`μs` `-1.00%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'complex256')|
| 1098 |12.771`μs`|12.609`μs` `-1.27%`|12.802`μs` `0.24%`|bench_core.CorrConv.time_convolve(1000, 10, 'same')|
| 1099 |10.557`ms`|10.424`ms` `-1.27%`|10.427`ms` `-1.24%`|bench_ufunc.UFunc.time_ufunc_types('power')|
| 1100 |1.803`ms`|1.780`ms` `-1.26%`|1.792`ms` `-0.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 4, 'f')|
| 1101 |78.657`μs`|77.675`μs` `-1.25%`|79.153`μs` `0.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 1, 'd')|
| 1102 |1.660`ms`|1.639`ms` `-1.24%`|1.747`ms` `5.26%`|bench_indexing.Indexing.time_op('indexes_rand_', 'np.ix_(I, I)', '')|
| 1103 |683.592`μs`|675.163`μs` `-1.23%`|680.069`μs` `-0.52%`|bench_function_base.Sort.time_argsort('heap', 'int64', ('sorted_block', 100))|
| 1104 |313.163`μs`|309.306`μs` `-1.23%`|328.547`μs` `4.91%`|bench_function_base.Percentile.time_percentile|
| 1105 |10.159`μs`|10.035`μs` `-1.22%`|10.150`μs` `-0.10%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int16'>, -43)|
| 1106 |595.074`μs`|587.811`μs` `-1.22%`|594.006`μs` `-0.18%`|bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint8', (2, 2))|
| 1107 |27.470`μs`|27.135`μs` `-1.22%`|27.347`μs` `-0.45%`|bench_ufunc.UFunc.time_ufunc_types('bitwise_not')|
| 1108 |16.906`μs`|16.701`μs` `-1.21%`|18.004`μs` `6.50%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 4, 'F')|
| 1109 |3.693`μs`|3.648`μs` `-1.21%`|3.654`μs` `-1.05%`|bench_indexing.IndexingStructured0D.time_scalar_all|
| 1110 |34.685`μs`|34.269`μs` `-1.20%`|34.482`μs` `-0.59%`|bench_lib.Nan.time_nancumprod(200, 90.0)|
| 1111 |2.935`ms`|2.900`ms` `-1.20%`|2.912`ms` `-0.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 4, 'd')|
| 1112 |178.294`μs`|176.164`μs` `-1.19%`|205.859`μs` `15.46%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 4, 'd')|
| 1113 |47.712`ms`|47.147`ms` `-1.18%`|47.319`ms` `-0.82%`|bench_ma.Concatenate.time_it('unmasked', 2000)|
| 1114 |924.934`μs`|914.050`μs` `-1.18%`|938.217`μs` `1.44%`|bench_ufunc.UFunc.time_ufunc_types('reciprocal')|
| 1115 |361.304`μs`|357.087`μs` `-1.17%`|358.471`μs` `-0.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 4, 'f')|
| 1116 |6.676`μs`|6.598`μs` `-1.16%`|7.190`μs` `7.70%`|bench_core.CorrConv.time_correlate(50, 100, 'valid')|
| 1117 |5.171`ms`|5.112`ms` `-1.15%`|5.123`ms` `-0.93%`|bench_ufunc.UFunc.time_ufunc_types('exp')|
| 1118 |3.574`μs`|3.533`μs` `-1.14%`|3.608`μs` `0.97%`|bench_itemselection.PutMask.time_sparse(True, 'float64')|
| 1119 |748.045`μs`|739.538`μs` `-1.14%`|764.538`μs` `2.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 4, 'd')|
| 1120 |2.258`μs`|2.233`μs` `-1.14%`|2.265`μs` `0.30%`|bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg(range(0, 3))|
| 1121 |2.256`μs`|2.230`μs` `-1.14%`|2.261`μs` `0.21%`|bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg([1])|
| 1122 |800.694`μs`|791.615`μs` `-1.13%`|801.150`μs` `0.06%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 2, 'd')|
| 1123 |107.982`μs`|106.758`μs` `-1.13%`|107.260`μs` `-0.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 4, 'd')|
| 1124 |48.107`μs`|47.562`μs` `-1.13%`|47.671`μs` `-0.91%`|bench_shape_base.Block.time_no_lists(10)|
| 1125 |1.108`ms`|1.095`ms` `-1.13%`|2.309`ms` `108.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 2, 'f')|
| 1126 |38.909`μs`|38.472`μs` `-1.12%`|39.180`μs` `0.70%`|bench_indexing.ScalarIndexing.time_assign_cast(0)|
| 1127 |839.932`μs`|830.549`μs` `-1.12%`|835.546`μs` `-0.52%`|bench_ufunc.UFunc.time_ufunc_types('fmod')|
| 1128 |664.924`μs`|657.506`μs` `-1.12%`|660.683`μs` `-0.64%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 1, 'd')|
| 1129 |890.892`μs`|880.967`μs` `-1.11%`|886.842`μs` `-0.45%`|bench_ufunc.UFunc.time_ufunc_types('modf')|
| 1130 |165.976`μs`|164.147`μs` `-1.10%`|175.862`μs` `5.96%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 4, 'd')|
| 1131 |465.130`μs`|460.027`μs` `-1.10%`|461.296`μs` `-0.82%`|bench_function_base.Sort.time_sort('quick', 'float64', ('random',))|
| 1132 |3.997`μs`|3.954`μs` `-1.09%`|4.054`μs` `1.42%`|bench_itemselection.PutMask.time_sparse(False, 'complex256')|
| 1133 |1.227`ms`|1.214`ms` `-1.09%`|1.221`ms` `-0.55%`|bench_core.PackBits.time_packbits_axis1(<class 'numpy.uint64'>)|
| 1134 |4.089`μs`|4.045`μs` `-1.08%`|4.124`μs` `0.85%`|bench_itemselection.PutMask.time_dense(True, 'longfloat')|
| 1135 |540.306`μs`|534.460`μs` `-1.08%`|560.051`μs` `3.65%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 4, 'd')|
| 1136 |57.563`μs`|56.941`μs` `-1.08%`|57.535`μs` `-0.05%`|bench_ufunc_strides.AVX_ldexp.time_ufunc('d', 1)|
| 1137 |461.335`μs`|456.396`μs` `-1.07%`|463.961`μs` `0.57%`|bench_function_base.Sort.time_sort('heap', 'int64', ('ordered',))|
| 1138 |5.684`ms`|5.623`ms` `-1.06%`|5.628`ms` `-0.98%`|bench_core.Core.time_identity_3000|
| 1139 |1.209`ms`|1.196`ms` `-1.06%`|1.510`ms` `24.91%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 1, 'd')|
| 1140 |184.878`μs`|182.927`μs` `-1.06%`|185.424`μs` `0.30%`|bench_shape_base.Block2D.time_block2d((64, 64), 'uint64', (4, 4))|
| 1141 |64.408`μs`|63.729`μs` `-1.05%`|64.648`μs` `0.37%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 2, 'd')|
| 1142 |899.601`μs`|890.133`μs` `-1.05%`|965.801`μs` `7.36%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 1, 'f')|
| 1143 |143.005`μs`|141.508`μs` `-1.05%`|143.205`μs` `0.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 2, 'f')|
| 1144 |4.749`μs`|4.700`μs` `-1.04%`|4.742`μs` `-0.14%`|bench_itemselection.PutMask.time_dense(False, 'complex128')|
| 1145 |39.881`μs`|39.466`μs` `-1.04%`|39.526`μs` `-0.89%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 1, 'd')|
| 1146 |7.402`μs`|7.326`μs` `-1.03%`|7.443`μs` `0.55%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'int16')|
| 1147 |1.367`ms`|1.353`ms` `-1.03%`|2.408`ms` `76.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 1, 'f')|
| 1148 |133.871`μs`|132.489`μs` `-1.03%`|135.087`μs` `0.91%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 2, 'd')|
| 1149 |48.824`μs`|48.320`μs` `-1.03%`|48.580`μs` `-0.50%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 2, 'f')|
| 1150 |258.062`μs`|255.402`μs` `-1.03%`|258.202`μs` `0.05%`|bench_core.CorrConv.time_correlate(100000, 10, 'same')|
| 1151 |159.312`μs`|157.670`μs` `-1.03%`|164.434`μs` `3.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 1, 'd')|
| 1152 |21.783`μs`|21.558`μs` `-1.03%`|22.302`μs` `2.38%`|bench_ma.UFunc.time_scalar(True, True, 100)|
| 1153 |81.060`μs`|80.226`μs` `-1.03%`|82.161`μs` `1.36%`|bench_ma.UFunc.time_scalar_1d(True, True, 1000)|
| 1154 |919.357`ns`|909.900`ns` `-1.03%`|920.482`ns` `0.12%`|bench_scalar.ScalarMath.time_multiplication('float64')|
| 1155 |2.493`ms`|2.468`ms` `-1.02%`|2.476`ms` `-0.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 4, 'd')|
| 1156 |15.943`ms`|15.782`ms` `-1.01%`|16.138`ms` `1.22%`|bench_io.LoadtxtCSVDateTime.time_loadtxt_csv_datetime(20000)|
| 1157 |60.178`μs`|59.570`μs` `-1.01%`|59.864`μs` `-0.52%`|bench_ma.UFunc.time_2d(False, False, 100)|
| 1158 |1.048`ms`|1.038`ms` `-1.01%`|1.085`ms` `3.49%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 2, 'f')|
| 1159 |103.749`μs`|102.707`μs` `-1.00%`|104.734`μs` `0.95%`|bench_linalg.Linalg.time_op('norm', 'complex64')|
| 1160 |15.205`μs`|15.052`μs` `-1.00%`|15.261`μs` `0.37%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'bool'>)|
| 1161 |1.381`ms`|1.367`ms` `-1.00%`|2.413`ms` `74.79%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 1, 'f')|
| 1162 |2.396`μs`|2.372`μs` `-1.00%`|2.413`μs` `0.70%`|bench_array_coercion.ArrayCoercionSmall.time_array_subok(5)|
| 1163 |135.301`μs`|133.951`μs` `-1.00%`|136.476`μs` `0.87%`|bench_shape_base.Block.time_nested(10)|
| 1164 |265.979`μs`|263.327`μs` `-1.00%`|277.394`μs` `4.29%`|bench_linalg.Linalg.time_op('det', 'int64')|
| 1165 |42.623`μs`|42.200`μs` `-0.99%`|42.387`μs` `-0.55%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 2, 'f')|
| 1166 |4.615`ms`|4.569`ms` `-0.99%`|4.599`ms` `-0.35%`|bench_indexing.IndexingSeparate.time_mmap_slicing|
| 1167 |123.037`μs`|121.825`μs` `-0.98%`|122.760`μs` `-0.23%`|bench_shape_base.Block2D.time_block2d((16, 16), 'uint32', (4, 4))|
| 1168 |1.786`ms`|1.769`ms` `-0.98%`|3.185`ms` `78.32%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 4, 'f')|
| 1169 |105.243`ms`|104.210`ms` `-0.98%`|104.222`ms` `-0.97%`|bench_io.LoadtxtCSVSkipRows.time_skiprows_csv(500)|
| 1170 |386.403`μs`|382.670`μs` `-0.97%`|401.119`μs` `3.81%`|bench_function_base.Sort.time_sort('quick', 'float64', ('sorted_block', 100))|
| 1171 |1.244`ms`|1.232`ms` `-0.97%`|1.232`ms` `-0.94%`|bench_lib.Nan.time_nanargmax(200000, 2.0)|
| 1172 |126.088`μs`|124.872`μs` `-0.96%`|125.560`μs` `-0.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 1, 'd')|
| 1173 |4.115`μs`|4.075`μs` `-0.96%`|4.122`μs` `0.18%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray(range(0, 3))|
| 1174 |179.482`μs`|177.764`μs` `-0.96%`|192.104`μs` `7.03%`|bench_io.LoadtxtCSVDateTime.time_loadtxt_csv_datetime(200)|
| 1175 |149.936`μs`|148.501`μs` `-0.96%`|153.164`μs` `2.15%`|bench_ma.Concatenate.time_it('ndarray+masked', 2)|
| 1176 |1.742`ms`|1.725`ms` `-0.96%`|2.974`ms` `70.74%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 2, 'd')|
| 1177 |158.103`μs`|156.606`μs` `-0.95%`|163.245`μs` `3.25%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 2, 'd')|
| 1178 |935.654`μs`|926.827`μs` `-0.94%`|960.145`μs` `2.62%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint8'>, 95])|
| 1179 |84.185`μs`|83.394`μs` `-0.94%`|83.993`μs` `-0.23%`|bench_function_base.Sort.time_sort('merge', 'float64', ('sorted_block', 100))|
| 1180 |15.084`μs`|14.942`μs` `-0.94%`|16.297`μs` `8.04%`|bench_ma.Indexing.time_1d(False, 1, 100)|
| 1181 |109.623`μs`|108.595`μs` `-0.94%`|110.230`μs` `0.55%`|bench_function_base.Sort.time_sort('quick', 'float64', ('reversed',))|
| 1182 |2.210`μs`|2.190`μs` `-0.93%`|2.193`μs` `-0.76%`|bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), array(3.)))|
| 1183 |777.673`μs`|770.436`μs` `-0.93%`|773.722`μs` `-0.51%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 1, 'd')|
| 1184 |1.198`ms`|1.187`ms` `-0.93%`|1.230`ms` `2.69%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 2, 'd')|
| 1185 |27.095`μs`|26.843`μs` `-0.93%`|27.342`μs` `0.91%`|bench_core.Core.time_vstack_l|
| 1186 |1.242`s`|1.231`s` `-0.92%`|1.235`s` `-0.55%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('bool'), 300000)|
| 1187 |992.016`μs`|982.884`μs` `-0.92%`|1.160`ms` `16.91%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 4, 'd')|
| 1188 |471.366`μs`|467.027`μs` `-0.92%`|467.254`μs` `-0.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 1, 'f')|
| 1189 |6.405`ms`|6.346`ms` `-0.92%`|6.369`ms` `-0.56%`|bench_ufunc.UFunc.time_ufunc_types('cosh')|
| 1190 |623.953`μs`|618.241`μs` `-0.92%`|619.212`μs` `-0.76%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint8'>, 64])|
| 1191 |9.188`ms`|9.105`ms` `-0.90%`|9.130`ms` `-0.63%`|bench_linalg.Eindot.time_inner_trans_a_ac|
| 1192 |1.065`ms`|1.056`ms` `-0.90%`|1.059`ms` `-0.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 1, 'f')|
| 1193 |140.768`μs`|139.508`μs` `-0.90%`|156.672`μs` `11.30%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 1, 'f')|
| 1194 |1.187`ms`|1.176`ms` `-0.89%`|1.187`ms` `0.03%`|bench_lib.Nan.time_nanargmin(200000, 0)|
| 1195 |35.329`μs`|35.015`μs` `-0.89%`|35.771`μs` `1.25%`|bench_lib.Nan.time_nansum(200, 2.0)|
| 1196 |139.841`μs`|138.608`μs` `-0.88%`|139.215`μs` `-0.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 1, 'f')|
| 1197 |3.720`μs`|3.688`μs` `-0.88%`|3.693`μs` `-0.75%`|bench_itemselection.PutMask.time_dense(True, 'float16')|
| 1198 |435.488`μs`|431.671`μs` `-0.88%`|433.004`μs` `-0.57%`|bench_core.CorrConv.time_correlate(50, 10000, 'same')|
| 1199 |523.170`μs`|518.605`μs` `-0.87%`|525.905`μs` `0.52%`|bench_function_base.Sort.time_argsort('heap', 'float64', ('ordered',))|
| 1200 |79.176`μs`|78.486`μs` `-0.87%`|78.723`μs` `-0.57%`|bench_function_base.Sort.time_argsort('quick', 'int64', ('uniform',))|
| 1201 |26.042`ms`|25.816`ms` `-0.87%`|31.251`ms` `20.00%`|bench_linalg.Eindot.time_matmul_trans_atc_a|
| 1202 |300.803`μs`|298.197`μs` `-0.87%`|324.110`μs` `7.75%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint64'>, 1535])|
| 1203 |3.744`μs`|3.712`μs` `-0.86%`|3.732`μs` `-0.34%`|bench_itemselection.PutMask.time_dense(True, 'float64')|
| 1204 |99.622`μs`|98.771`μs` `-0.86%`|98.983`μs` `-0.64%`|bench_lib.Nan.time_nanmedian(200, 50.0)|
| 1205 |3.076`μs`|3.050`μs` `-0.84%`|3.094`μs` `0.58%`|bench_io.Copy.time_cont_assign('int16')|
| 1206 |12.500`μs`|12.395`μs` `-0.84%`|12.488`μs` `-0.10%`|bench_io.Copy.time_strided_copy('float32')|
| 1207 |197.511`μs`|195.859`μs` `-0.84%`|202.238`μs` `2.39%`|bench_core.Core.time_array_float_l1000_dtype|
| 1208 |1.120`ms`|1.111`ms` `-0.84%`|1.191`ms` `6.34%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 4, 'f')|
| 1209 |1.396`ms`|1.384`ms` `-0.83%`|1.386`ms` `-0.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 2, 'f')|
| 1210 |556.742`μs`|552.110`μs` `-0.83%`|569.283`μs` `2.25%`|bench_function_base.Sort.time_argsort('heap', 'float64', ('reversed',))|
| 1211 |143.699`μs`|142.530`μs` `-0.81%`|146.014`μs` `1.61%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 1, 'd')|
| 1212 |64.955`μs`|64.429`μs` `-0.81%`|64.486`μs` `-0.72%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 4, 'f')|
| 1213 |78.817`μs`|78.182`μs` `-0.81%`|79.310`μs` `0.63%`|bench_function_base.Median.time_odd_inplace|
| 1214 |243.269`μs`|241.313`μs` `-0.80%`|243.321`μs` `0.02%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 4, 'd')|
| 1215 |1.290`ms`|1.280`ms` `-0.80%`|2.070`ms` `60.47%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 2, 'd')|
| 1216 |161.698`μs`|160.404`μs` `-0.80%`|165.269`μs` `2.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 4, 'd')|
| 1217 |59.105`μs`|58.633`μs` `-0.80%`|58.924`μs` `-0.31%`|bench_ma.UFunc.time_scalar_1d(True, True, 10)|
| 1218 |1.870`ms`|1.855`ms` `-0.80%`|1.866`ms` `-0.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 4, 'd')|
| 1219 |102.536`μs`|101.722`μs` `-0.79%`|105.505`μs` `2.90%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 2, 'd')|
| 1220 |145.265`μs`|144.118`μs` `-0.79%`|146.177`μs` `0.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 2, 'f')|
| 1221 |921.369`μs`|914.217`μs` `-0.78%`|984.926`μs` `6.90%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 1, 'd')|
| 1222 |3.890`ms`|3.860`ms` `-0.77%`|4.068`ms` `4.59%`|bench_ma.UFunc.time_2d(True, True, 1000)|
| 1223 |1.039`ms`|1.031`ms` `-0.77%`|1.034`ms` `-0.50%`|bench_core.CorrConv.time_convolve(1000, 1000, 'full')|
| 1224 |2.626`μs`|2.606`μs` `-0.77%`|2.608`μs` `-0.70%`|bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'bool'>)|
| 1225 |625.759`μs`|620.976`μs` `-0.76%`|625.682`μs` `-0.01%`|bench_function_base.Sort.time_argsort('merge', 'float64', ('random',))|
| 1226 |100.825`μs`|100.058`μs` `-0.76%`|101.830`μs` `1.00%`|bench_lib.Nan.time_nanmin(200000, 2.0)|
| 1227 |77.909`μs`|77.317`μs` `-0.76%`|77.680`μs` `-0.29%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 1, 'd')|
| 1228 |210.737`μs`|209.137`μs` `-0.76%`|210.093`μs` `-0.31%`|bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'bool'>)|
| 1229 |18.541`μs`|18.401`μs` `-0.76%`|18.524`μs` `-0.10%`|bench_reduce.MinMax.time_min(<class 'numpy.float64'>)|
| 1230 |79.250`μs`|78.650`μs` `-0.76%`|82.931`μs` `4.65%`|bench_ma.UFunc.time_scalar_1d(False, True, 10)|
| 1231 |706.480`μs`|701.140`μs` `-0.76%`|702.240`μs` `-0.60%`|bench_ufunc.UFunc.time_ufunc_types('positive')|
| 1232 |1.044`ms`|1.036`ms` `-0.74%`|1.050`ms` `0.56%`|bench_random.RNG.time_raw('Philox')|
| 1233 |20.577`ms`|20.425`ms` `-0.74%`|20.503`ms` `-0.36%`|bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'object'>)|
| 1234 |2.389`μs`|2.371`μs` `-0.74%`|2.411`μs` `0.91%`|bench_array_coercion.ArrayCoercionSmall.time_array_no_copy(5)|
| 1235 |587.817`μs`|583.505`μs` `-0.73%`|609.617`μs` `3.71%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 1, 'f')|
| 1236 |15.483`μs`|15.370`μs` `-0.73%`|16.038`μs` `3.59%`|bench_ma.Indexing.time_0d(False, 2, 1000)|
| 1237 |1.847`ms`|1.833`ms` `-0.73%`|3.045`ms` `64.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 4, 'd')|
| 1238 |94.649`μs`|93.966`μs` `-0.72%`|116.251`μs` `22.82%`|bench_core.CorrConv.time_correlate(1000, 100, 'full')|
| 1239 |8.565`μs`|8.504`μs` `-0.72%`|8.664`μs` `1.16%`|bench_core.CorrConv.time_correlate(50, 100, 'same')|
| 1240 |161.553`μs`|160.395`μs` `-0.72%`|170.065`μs` `5.27%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 4, 'd')|
| 1241 |920.142`μs`|913.634`μs` `-0.71%`|920.592`μs` `0.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 2, 'd')|
| 1242 |868.801`ns`|862.687`ns` `-0.70%`|866.237`ns` `-0.30%`|bench_overrides.ArrayFunction.time_mock_broadcast_to_numpy|
| 1243 |21.694`ms`|21.542`ms` `-0.70%`|24.800`ms` `14.32%`|bench_app.MaxesOfDots.time_it|
| 1244 |1.734`ms`|1.722`ms` `-0.70%`|3.010`ms` `73.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 1, 'd')|
| 1245 |17.005`μs`|16.887`μs` `-0.70%`|17.775`μs` `4.52%`|bench_ma.Indexing.time_0d(True, 2, 1000)|
| 1246 |2.267`ms`|2.251`ms` `-0.69%`|2.252`ms` `-0.66%`|bench_lib.Nan.time_nanargmin(200000, 50.0)|
| 1247 |11.209`μs`|11.132`μs` `-0.69%`|11.146`μs` `-0.56%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 1, 'D')|
| 1248 |295.714`μs`|293.683`μs` `-0.69%`|302.949`μs` `2.45%`|bench_lib.Nan.time_nanpercentile(200, 50.0)|
| 1249 |4.103`s`|4.075`s` `-0.68%`|4.095`s` `-0.21%`|bench_ufunc_strides.LogisticRegression.time_train(<class 'numpy.float32'>)|
| 1250 |99.635`μs`|98.957`μs` `-0.68%`|100.582`μs` `0.95%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 2, 'd')|
| 1251 |2.465`ms`|2.448`ms` `-0.68%`|3.495`ms` `41.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 2, 'd')|
| 1252 |492.649`μs`|489.323`μs` `-0.68%`|491.505`μs` `-0.23%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 1, 'f')|
| 1253 |1.079`ms`|1.072`ms` `-0.67%`|1.079`ms` `-0.03%`|bench_lib.Nan.time_nansum(200000, 0.1)|
| 1254 |489.149`μs`|485.859`μs` `-0.67%`|498.548`μs` `1.92%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 2, 'd')|
| 1255 |919.142`μs`|912.967`μs` `-0.67%`|937.009`μs` `1.94%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'complex128')|
| 1256 |30.851`μs`|30.645`μs` `-0.67%`|30.750`μs` `-0.33%`|bench_lib.Nan.time_nancumsum(200, 50.0)|
| 1257 |349.610`μs`|347.270`μs` `-0.67%`|348.943`μs` `-0.19%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 2, 'f')|
| 1258 |9.612`μs`|9.548`μs` `-0.67%`|9.649`μs` `0.38%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'int32')|
| 1259 |48.966`μs`|48.641`μs` `-0.67%`|48.650`μs` `-0.65%`|bench_core.CorrConv.time_convolve(50, 1000, 'valid')|
| 1260 |42.538`μs`|42.255`μs` `-0.66%`|42.408`μs` `-0.31%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('complex128', 100)|
| 1261 |468.378`μs`|465.275`μs` `-0.66%`|465.359`μs` `-0.64%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 2, 'f')|
| 1262 |38.449`μs`|38.195`μs` `-0.66%`|38.497`μs` `0.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 2, 'f')|
| 1263 |952.010`ns`|945.725`ns` `-0.66%`|978.517`ns` `2.78%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray(1)|
| 1264 |2.466`μs`|2.450`μs` `-0.65%`|2.484`μs` `0.72%`|bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), array(3.), subok=True, where=True))|
| 1265 |464.844`μs`|461.823`μs` `-0.65%`|463.800`μs` `-0.22%`|bench_function_base.Sort.time_argsort('quick', 'float64', ('sorted_block', 10))|
| 1266 |1.493`ms`|1.483`ms` `-0.63%`|1.540`ms` `3.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 2, 'd')|
| 1267 |19.997`μs`|19.870`μs` `-0.63%`|19.910`μs` `-0.43%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'numpy.int8'>)|
| 1268 |1.589`ms`|1.579`ms` `-0.62%`|1.589`ms` `-0.04%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 4, 'd')|
| 1269 |9.051`ms`|8.995`ms` `-0.61%`|9.001`ms` `-0.55%`|bench_core.CorrConv.time_correlate(100000, 100, 'same')|
| 1270 |59.832`μs`|59.470`μs` `-0.60%`|59.568`μs` `-0.44%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 1, 'd')|
| 1271 |263.834`μs`|262.259`μs` `-0.60%`|285.516`μs` `8.22%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint16'>, 1024])|
| 1272 |80.046`μs`|79.573`μs` `-0.59%`|81.053`μs` `1.26%`|bench_function_base.Sort.time_argsort('merge', 'int64', ('sorted_block', 100))|
| 1273 |430.568`μs`|428.024`μs` `-0.59%`|449.192`μs` `4.33%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint64'>, 1024])|
| 1274 |65.563`ms`|65.183`ms` `-0.58%`|65.411`ms` `-0.23%`|bench_ma.Concatenate.time_it('unmasked+masked', 2000)|
| 1275 |7.130`ms`|7.089`ms` `-0.58%`|7.107`ms` `-0.32%`|bench_ufunc.UFunc.time_ufunc_types('sin')|
| 1276 |944.290`μs`|938.872`μs` `-0.57%`|941.967`μs` `-0.25%`|bench_ufunc.UFunc.time_ufunc_types('mod')|
| 1277 |36.287`μs`|36.080`μs` `-0.57%`|36.731`μs` `1.22%`|bench_random.Randint_dtype.time_randint_fast('bool')|
| 1278 |9.164`ms`|9.112`ms` `-0.57%`|10.470`ms` `14.25%`|bench_linalg.Eindot.time_inner_trans_a_a|
| 1279 |28.507`μs`|28.345`μs` `-0.57%`|28.412`μs` `-0.33%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 2, 'F')|
| 1280 |123.188`μs`|122.501`μs` `-0.56%`|125.981`μs` `2.27%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 4, 'd')|
| 1281 |103.076`ms`|102.505`ms` `-0.55%`|103.417`ms` `0.33%`|bench_core.CorrConv.time_correlate(100000, 1000, 'same')|
| 1282 |290.954`μs`|289.350`μs` `-0.55%`|291.336`μs` `0.13%`|bench_lib.Nan.time_nanquantile(200, 50.0)|
| 1283 |1.032`ms`|1.026`ms` `-0.55%`|1.170`ms` `13.33%`|bench_core.CorrConv.time_correlate(1000, 1000, 'full')|
| 1284 |308.395`μs`|306.703`μs` `-0.55%`|323.408`μs` `4.87%`|bench_random.RNG.time_32bit('MT19937')|
| 1285 |1.386`ms`|1.378`ms` `-0.55%`|2.375`ms` `71.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 1, 'f')|
| 1286 |236.868`μs`|235.580`μs` `-0.54%`|238.014`μs` `0.48%`|bench_core.Core.time_array_int_l1000|
| 1287 |463.789`μs`|461.275`μs` `-0.54%`|461.796`μs` `-0.43%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 1, 'f')|
| 1288 |2.328`ms`|2.315`ms` `-0.54%`|2.328`ms` `0.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 1, 'd')|
| 1289 |327.294`μs`|325.579`μs` `-0.52%`|342.423`μs` `4.62%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint64'>, 1024])|
| 1290 |34.004`μs`|33.825`μs` `-0.52%`|34.702`μs` `2.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 1, 'f')|
| 1291 |2.171`ms`|2.160`ms` `-0.52%`|3.535`ms` `62.84%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 1, 'f')|
| 1292 |21.493`μs`|21.381`μs` `-0.52%`|21.445`μs` `-0.23%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'complex128')|
| 1293 |180.553`μs`|179.623`μs` `-0.52%`|179.660`μs` `-0.49%`|bench_ufunc.UFunc.time_ufunc_types('gcd')|
| 1294 |107.895`μs`|107.344`μs` `-0.51%`|107.514`μs` `-0.35%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 4, 'd')|
| 1295 |12.719`μs`|12.655`μs` `-0.51%`|12.952`μs` `1.83%`|bench_core.CorrConv.time_convolve(1000, 10, 'full')|
| 1296 |1.184`ms`|1.179`ms` `-0.50%`|1.184`ms` `-0.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 2, 'd')|
| 1297 |20.108`μs`|20.008`μs` `-0.50%`|20.735`μs` `3.11%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 4, 'D')|
| 1298 |1.984`ms`|1.975`ms` `-0.49%`|1.980`ms` `-0.22%`|bench_core.UnpackBits.time_unpackbits_axis0|
| 1299 |188.254`μs`|187.338`μs` `-0.49%`|196.186`μs` `4.21%`|bench_ufunc.UFunc.time_ufunc_types('isinf')|
| 1300 |2.441`ms`|2.429`ms` `-0.48%`|2.431`ms` `-0.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 4, 'd')|
| 1301 |69.384`μs`|69.053`μs` `-0.48%`|69.092`μs` `-0.42%`|bench_io.CopyTo.time_copyto_8_dense|
| 1302 |2.737`ms`|2.724`ms` `-0.48%`|2.739`ms` `0.09%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 2, 'd')|
| 1303 |733.434`μs`|729.976`μs` `-0.47%`|730.163`μs` `-0.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 4, 'd')|
| 1304 |750.629`μs`|747.174`μs` `-0.46%`|786.774`μs` `4.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 1, 'd')|
| 1305 |11.475`μs`|11.422`μs` `-0.46%`|11.428`μs` `-0.41%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'int16')|
| 1306 |42.088`μs`|41.897`μs` `-0.45%`|41.997`μs` `-0.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 2, 'f')|
| 1307 |106.941`ms`|106.459`ms` `-0.45%`|107.428`ms` `0.45%`|bench_records.Records.time_fromarrays_formats_as_list|
| 1308 |2.256`μs`|2.246`μs` `-0.44%`|2.247`μs` `-0.39%`|bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg(array([5]))|
| 1309 |2.504`ms`|2.493`ms` `-0.44%`|2.504`ms` `0.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 4, 'd')|
| 1310 |2.120`μs`|2.111`μs` `-0.43%`|2.138`μs` `0.85%`|bench_overrides.ArrayFunction.time_mock_concatenate_many|
| 1311 |32.657`μs`|32.525`μs` `-0.41%`|33.021`μs` `1.11%`|bench_io.Copy.time_strided_assign('complex64')|
| 1312 |129.520`μs`|128.995`μs` `-0.41%`|129.304`μs` `-0.17%`|bench_shape_base.Block2D.time_block2d((128, 128), 'uint32', (2, 2))|
| 1313 |974.454`μs`|970.551`μs` `-0.40%`|974.717`μs` `0.03%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 4, 'd')|
| 1314 |15.607`μs`|15.545`μs` `-0.40%`|15.845`μs` `1.52%`|bench_io.Copy.time_cont_assign('complex64')|
| 1315 |9.468`ms`|9.431`ms` `-0.40%`|9.456`ms` `-0.14%`|bench_linalg.Eindot.time_dot_trans_a_atc|
| 1316 |1.092`ms`|1.088`ms` `-0.40%`|1.094`ms` `0.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 2, 'f')|
| 1317 |1.897`ms`|1.890`ms` `-0.38%`|1.890`ms` `-0.37%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 2, 'd')|
| 1318 |15.414`μs`|15.356`μs` `-0.38%`|16.517`μs` `7.16%`|bench_ma.Indexing.time_0d(False, 1, 1000)|
| 1319 |3.718`ms`|3.704`ms` `-0.37%`|3.749`ms` `0.84%`|bench_lib.Nan.time_nanpercentile(200000, 2.0)|
| 1320 |695.620`μs`|693.038`μs` `-0.37%`|765.851`μs` `10.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 2, 'd')|
| 1321 |551.747`μs`|549.700`μs` `-0.37%`|979.114`μs` `77.46%`|bench_linalg.Eindot.time_einsum_i_ij_j|
| 1322 |1.188`ms`|1.183`ms` `-0.37%`|1.200`ms` `1.04%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'longfloat')|
| 1323 |552.705`μs`|550.663`μs` `-0.37%`|564.228`μs` `2.08%`|bench_function_base.Sort.time_argsort('quick', 'float64', ('random',))|
| 1324 |27.058`μs`|26.959`μs` `-0.37%`|27.379`μs` `1.19%`|bench_ma.UFunc.time_scalar(False, False, 10)|
| 1325 |20.021`μs`|19.948`μs` `-0.36%`|20.240`μs` `1.10%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'numpy.int32'>)|
| 1326 |1.333`ms`|1.328`ms` `-0.36%`|1.347`ms` `1.04%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'numpy.int16'>)|
| 1327 |8.444`μs`|8.413`μs` `-0.36%`|8.433`μs` `-0.12%`|bench_scalar.ScalarMath.time_power_of_two('longfloat')|
| 1328 |596.400`μs`|594.270`μs` `-0.36%`|598.682`μs` `0.38%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint8'>, 64])|
| 1329 |571.094`μs`|569.061`μs` `-0.36%`|571.558`μs` `0.08%`|bench_ufunc.UFunc.time_ufunc_types('logical_and')|
| 1330 |5.786`ms`|5.766`ms` `-0.35%`|5.770`ms` `-0.27%`|bench_ufunc.UFunc.time_ufunc_types('arccosh')|
| 1331 |15.303`μs`|15.251`μs` `-0.34%`|15.468`μs` `1.08%`|bench_function_base.Sort.time_sort('merge', 'float64', ('reversed',))|
| 1332 |926.077`μs`|922.967`μs` `-0.34%`|952.676`μs` `2.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 2, 'd')|
| 1333 |60.801`μs`|60.597`μs` `-0.34%`|61.235`μs` `0.71%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 1, 'f')|
| 1334 |664.137`μs`|661.912`μs` `-0.34%`|665.850`μs` `0.26%`|bench_ma.Concatenate.time_it('ndarray+masked', 100)|
| 1335 |250.231`μs`|249.402`μs` `-0.33%`|277.178`μs` `10.77%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint16'>, 1024])|
| 1336 |10.516`μs`|10.482`μs` `-0.33%`|10.698`μs` `1.72%`|bench_scalar.ScalarMath.time_addition_pyint('int16')|
| 1337 |485.618`μs`|484.027`μs` `-0.33%`|487.777`μs` `0.44%`|bench_function_base.Sort.time_sort('merge', 'float64', ('random',))|
| 1338 |606.734`μs`|604.756`μs` `-0.33%`|618.534`μs` `1.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 4, 'f')|
| 1339 |1.619`ms`|1.613`ms` `-0.32%`|1.623`ms` `0.25%`|bench_io.LoadtxtCSVDateTime.time_loadtxt_csv_datetime(2000)|
| 1340 |16.434`μs`|16.381`μs` `-0.32%`|16.893`μs` `2.79%`|bench_ma.Indexing.time_1d(True, 1, 100)|
| 1341 |931.601`μs`|928.675`μs` `-0.31%`|952.717`μs` `2.27%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 1, 'f')|
| 1342 |56.740`μs`|56.568`μs` `-0.30%`|61.624`μs` `8.61%`|bench_function_base.Sort.time_sort('quick', 'int64', ('ordered',))|
| 1343 |16.889`μs`|16.838`μs` `-0.30%`|17.084`μs` `1.15%`|bench_function_base.Sort.time_argsort('merge', 'float64', ('reversed',))|
| 1344 |141.610`μs`|141.184`μs` `-0.30%`|159.686`μs` `12.76%`|bench_ma.Concatenate.time_it('unmasked+masked', 2)|
| 1345 |825.893`μs`|823.431`μs` `-0.30%`|825.239`μs` `-0.08%`|bench_function_base.Sort.time_argsort('heap', 'int16', ('random',))|
| 1346 |15.191`μs`|15.147`μs` `-0.29%`|15.323`μs` `0.87%`|bench_io.Copy.time_strided_copy('float64')|
| 1347 |16.495`ms`|16.448`ms` `-0.29%`|16.544`ms` `0.30%`|bench_records.Records.time_fromstring_formats_as_list|
| 1348 |711.093`μs`|709.073`μs` `-0.28%`|734.221`μs` `3.25%`|bench_function_base.Sort.time_sort('heap', 'float64', ('random',))|
| 1349 |26.855`μs`|26.779`μs` `-0.28%`|28.453`μs` `5.95%`|bench_ma.UFunc.time_scalar(False, False, 1000)|
| 1350 |757.257`μs`|755.114`μs` `-0.28%`|757.864`μs` `0.08%`|bench_function_base.Sort.time_argsort('heap', 'int16', ('sorted_block', 100))|
| 1351 |238.100`μs`|237.436`μs` `-0.28%`|303.721`μs` `27.56%`|bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint16'>, 2047])|
| 1352 |796.051`μs`|793.829`μs` `-0.28%`|804.508`μs` `1.06%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 2, 'd')|
| 1353 |315.491`μs`|314.621`μs` `-0.28%`|341.444`μs` `8.23%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint64'>, 1024])|
| 1354 |16.527`μs`|16.481`μs` `-0.27%`|16.959`μs` `2.62%`|bench_ma.Indexing.time_1d(True, 1, 1000)|
| 1355 |1.236`ms`|1.233`ms` `-0.27%`|1.278`ms` `3.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 2, 'd')|
| 1356 |132.813`ms`|132.451`ms` `-0.27%`|134.767`ms` `1.47%`|bench_records.Records.time_fromarrays_formats_as_string|
| 1357 |923.082`ns`|920.595`ns` `-0.27%`|921.621`ns` `-0.16%`|bench_scalar.ScalarMath.time_addition('float64')|
| 1358 |599.340`μs`|597.728`μs` `-0.27%`|600.211`μs` `0.15%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 2, 'f')|
| 1359 |74.812`μs`|74.619`μs` `-0.26%`|74.991`μs` `0.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 2, 'd')|
| 1360 |309.565`μs`|308.841`μs` `-0.23%`|311.215`μs` `0.53%`|bench_shape_base.Block2D.time_block2d((512, 512), 'uint8', (2, 2))|
| 1361 |5.370`μs`|5.358`μs` `-0.22%`|5.570`μs` `3.72%`|bench_core.CorrConv.time_correlate(1000, 1000, 'valid')|
| 1362 |974.144`μs`|972.009`μs` `-0.22%`|987.551`μs` `1.38%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 4, 'f')|
| 1363 |2.207`ms`|2.202`ms` `-0.21%`|2.258`ms` `2.31%`|bench_random.Permutation.time_permutation_2d|
| 1364 |66.176`μs`|66.038`μs` `-0.21%`|67.846`μs` `2.52%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 4, 'f')|
| 1365 |477.495`μs`|476.527`μs` `-0.20%`|481.729`μs` `0.89%`|bench_function_base.Sort.time_sort('heap', 'float64', ('reversed',))|
| 1366 |238.198`μs`|237.718`μs` `-0.20%`|281.628`μs` `18.23%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint16'>, 95])|
| 1367 |1.645`ms`|1.642`ms` `-0.20%`|1.727`ms` `4.99%`|bench_lib.Nan.time_nanargmin(200000, 90.0)|
| 1368 |1.351`ms`|1.348`ms` `-0.20%`|1.353`ms` `0.16%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 4, 'd')|
| 1369 |72.095`μs`|71.953`μs` `-0.20%`|73.790`μs` `2.35%`|bench_function_base.Sort.time_sort('quick', 'float64', ('ordered',))|
| 1370 |69.504`μs`|69.368`μs` `-0.20%`|71.941`μs` `3.51%`|bench_shape_base.Block2D.time_block2d((64, 64), 'uint16', (2, 2))|
| 1371 |1.687`ms`|1.684`ms` `-0.19%`|2.870`ms` `70.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 1, 'd')|
| 1372 |39.378`μs`|39.304`μs` `-0.19%`|39.847`μs` `1.19%`|bench_ma.UFunc.time_2d(False, True, 10)|
| 1373 |14.857`μs`|14.829`μs` `-0.19%`|14.951`μs` `0.63%`|bench_io.LoadtxtCSVComments.time_comment_loadtxt_csv(10)|
| 1374 |1.709`ms`|1.706`ms` `-0.18%`|2.964`ms` `73.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 1, 'f')|
| 1375 |35.833`μs`|35.768`μs` `-0.18%`|36.366`μs` `1.49%`|bench_ma.UFunc.time_1d(False, False, 100)|
| 1376 |2.531`ms`|2.526`ms` `-0.18%`|3.822`ms` `51.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 4, 'd')|
| 1377 |41.222`μs`|41.150`μs` `-0.17%`|41.362`μs` `0.34%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float32', 100)|
| 1378 |1.216`ms`|1.214`ms` `-0.17%`|1.217`ms` `0.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 2, 'f')|
| 1379 |2.284`ms`|2.280`ms` `-0.16%`|2.312`ms` `1.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 2, 'f')|
| 1380 |602.301`μs`|601.339`μs` `-0.16%`|603.228`μs` `0.15%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 4, 'f')|
| 1381 |48.805`μs`|48.729`μs` `-0.16%`|48.881`μs` `0.16%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 1, 'd')|
| 1382 |49.058`μs`|48.985`μs` `-0.15%`|51.210`μs` `4.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 1, 'd')|
| 1383 |102.069`μs`|101.929`μs` `-0.14%`|103.940`μs` `1.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 1, 'f')|
| 1384 |205.629`μs`|205.362`μs` `-0.13%`|217.642`μs` `5.84%`|bench_linalg.Linalg.time_op('det', 'float64')|
| 1385 |139.194`μs`|139.014`μs` `-0.13%`|141.845`μs` `1.90%`|bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'numpy.int8'>)|
| 1386 |2.068`ms`|2.066`ms` `-0.12%`|2.079`ms` `0.54%`|bench_shape_base.Block2D.time_block2d((512, 512), 'uint64', (4, 4))|
| 1387 |1.658`μs`|1.656`μs` `-0.12%`|1.658`μs` `-0.03%`|bench_io.Copy.time_memcpy('int8')|
| 1388 |441.108`μs`|440.587`μs` `-0.12%`|474.983`μs` `7.68%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint32'>, 1024])|
| 1389 |1.398`ms`|1.397`ms` `-0.11%`|1.435`ms` `2.60%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 1, 'd')|
| 1390 |1.251`ms`|1.249`ms` `-0.11%`|1.264`ms` `1.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 4, 'f')|
| 1391 |223.616`μs`|223.388`μs` `-0.10%`|226.736`μs` `1.40%`|bench_shape_base.Block2D.time_block2d((128, 128), 'uint32', (4, 4))|
| 1392 |26.334`μs`|26.308`μs` `-0.10%`|26.362`μs` `0.10%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 2, 'D')|
| 1393 |5.720`μs`|5.714`μs` `-0.10%`|5.746`μs` `0.46%`|bench_io.Copy.time_strided_assign('int8')|
| 1394 |145.132`μs`|144.995`μs` `-0.09%`|145.968`μs` `0.58%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 1, 'd')|
| 1395 |524.229`μs`|523.755`μs` `-0.09%`|524.580`μs` `0.07%`|bench_function_base.Sort.time_argsort('heap', 'int16', ('ordered',))|
| 1396 |645.948`μs`|645.381`μs` `-0.09%`|675.240`μs` `4.53%`|bench_function_base.Sort.time_sort('heap', 'float64', ('sorted_block', 100))|
| 1397 |58.179`μs`|58.129`μs` `-0.09%`|58.353`μs` `0.30%`|bench_ufunc_strides.AVX_ldexp.time_ufunc('d', 4)|
| 1398 |767.743`μs`|767.114`μs` `-0.08%`|768.507`μs` `0.10%`|bench_function_base.Sort.time_argsort('heap', 'float64', ('sorted_block', 100))|
| 1399 |88.332`μs`|88.261`μs` `-0.08%`|88.835`μs` `0.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 2, 'd')|
| 1400 |2.249`ms`|2.247`ms` `-0.07%`|3.817`ms` `69.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 1, 'f')|
| 1401 |7.895`μs`|7.889`μs` `-0.07%`|8.696`μs` `10.14%`|bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'object'>)|
| 1402 |36.566`μs`|36.541`μs` `-0.07%`|37.932`μs` `3.73%`|bench_function_base.Sort.time_sort('heap', 'int64', ('uniform',))|
| 1403 |60.434`μs`|60.393`μs` `-0.07%`|61.198`μs` `1.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 2, 'f')|
| 1404 |170.170`μs`|170.058`μs` `-0.07%`|179.108`μs` `5.25%`|bench_random.Permutation.time_permutation_1d|
| 1405 |928.369`μs`|927.800`μs` `-0.06%`|929.384`μs` `0.11%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 1, 'd')|
| 1406 |112.537`μs`|112.474`μs` `-0.06%`|113.087`μs` `0.49%`|bench_linalg.Linalg.time_op('norm', 'float16')|
| 1407 |604.799`μs`|604.506`μs` `-0.05%`|610.212`μs` `0.89%`|bench_function_base.Sort.time_sort('heap', 'int64', ('sorted_block', 1000))|
| 1408 |118.142`ms`|118.121`ms` `-0.02%`|119.434`ms` `1.09%`|bench_import.Import.time_numpy|
| 1409 |507.555`μs`|507.505`μs` `-0.01%`|1.117`ms` `120.02%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 4, 'f')|
| 1410 |1.208`ms`|483.823`μs` `-59.94%`|482.374`μs` `-60.06%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 4, 'f')|
| 1411 |1.222`ms`|488.570`μs` `-60.03%`|488.338`μs` `-60.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 4, 'f')|
| 1412 |1.145`ms`|462.004`μs` `-59.66%`|458.421`μs` `-59.97%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 1, 'f')|
| 1413 |89.961`μs`|36.754`μs` `-59.14%`|36.315`μs` `-59.63%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 2, 'D')|
| 1414 |76.447`μs`|34.580`μs` `-54.77%`|33.811`μs` `-55.77%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 1, 'D')|
| 1415 |581.819`μs`|273.097`μs` `-53.06%`|257.538`μs` `-55.74%`|bench_core.CorrConv.time_correlate(100000, 10, 'valid')|
| 1416 |1.921`ms`|869.200`μs` `-54.76%`|866.162`μs` `-54.92%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 2, 'f')|
| 1417 |1.867`ms`|864.777`μs` `-53.68%`|850.585`μs` `-54.44%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 1, 'f')|
| 1418 |2.228`ms`|1.035`ms` `-53.53%`|1.021`ms` `-54.19%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 2, 'f')|
| 1419 |70.906`μs`|32.904`μs` `-53.59%`|32.523`μs` `-54.13%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 1, 'F')|
| 1420 |72.666`μs`|34.499`μs` `-52.52%`|33.786`μs` `-53.50%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 2, 'F')|
| 1421 |2.298`ms`|1.092`ms` `-52.48%`|1.087`ms` `-52.68%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 4, 'd')|
| 1422 |2.220`ms`|1.061`ms` `-52.21%`|1.058`ms` `-52.35%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 4, 'f')|
| 1423 |2.124`ms`|1.034`ms` `-51.33%`|1.031`ms` `-51.49%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 2, 'd')|
| 1424 |203.310`μs`|102.063`μs` `-49.80%`|98.751`μs` `-51.43%`|bench_lib.Nan.time_nanmin(200000, 50.0)|
| 1425 |1.800`ms`|909.662`μs` `-49.47%`|901.162`μs` `-49.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 2, 'd')|
| 1426 |2.121`ms`|1.157`ms` `-45.47%`|1.153`ms` `-45.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 1, 'd')|
| 1427 |1.055`ms`|584.644`μs` `-44.57%`|582.558`μs` `-44.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 2, 'f')|
| 1428 |2.136`ms`|1.234`ms` `-42.21%`|1.184`ms` `-44.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 2, 'd')|
| 1429 |1.987`ms`|1.205`ms` `-39.37%`|1.104`ms` `-44.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 2, 'f')|
| 1430 |1.292`ms`|768.436`μs` `-40.55%`|759.900`μs` `-41.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 1, 'd')|
| 1431 |1.438`ms`|865.662`μs` `-39.79%`|856.758`μs` `-40.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 4, 'd')|
| 1432 |1.177`ms`|1.172`ms` `-0.40%`|702.694`μs` `-40.29%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 1, 'd')|
| 1433 |1.463`ms`|884.239`μs` `-39.56%`|875.580`μs` `-40.15%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 4, 'd')|
| 1434 |3.104`ms`|1.980`ms` `-36.23%`|1.957`ms` `-36.97%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 1, 'd')|
| 1435 |7.281`ms`|7.597`ms` `4.34%`|4.602`ms` `-36.79%`|bench_linalg.Linalg.time_op('pinv', 'float32')|
| 1436 |2.992`ms`|2.969`ms` `-0.76%`|1.912`ms` `-36.11%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 1, 'd')|
| 1437 |3.222`ms`|2.105`ms` `-34.66%`|2.073`ms` `-35.65%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 4, 'd')|
| 1438 |2.932`ms`|1.956`ms` `-33.26%`|1.888`ms` `-35.61%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 1, 'd')|
| 1439 |2.774`ms`|1.822`ms` `-34.34%`|1.798`ms` `-35.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 4, 'f')|
| 1440 |3.162`ms`|3.272`ms` `3.47%`|2.059`ms` `-34.90%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 4, 'd')|
| 1441 |2.738`ms`|1.832`ms` `-33.10%`|1.806`ms` `-34.04%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 4, 'f')|
| 1442 |2.590`ms`|1.745`ms` `-32.61%`|1.715`ms` `-33.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 1, 'f')|
| 1443 |2.623`ms`|1.746`ms` `-33.43%`|1.740`ms` `-33.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 1, 'f')|
| 1444 |2.951`ms`|2.967`ms` `0.52%`|1.974`ms` `-33.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 2, 'd')|
| 1445 |2.566`ms`|2.593`ms` `1.02%`|1.749`ms` `-31.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 1, 'f')|
| 1446 |2.656`ms`|2.707`ms` `1.93%`|1.822`ms` `-31.40%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 4, 'f')|
| 1447 |2.552`ms`|2.593`ms` `1.60%`|1.755`ms` `-31.23%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 2, 'f')|
| 1448 |2.638`ms`|2.589`ms` `-1.87%`|1.857`ms` `-29.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 2, 'f')|
| 1449 |1.358`ms`|1.298`ms` `-4.43%`|966.509`μs` `-28.85%`|bench_ufunc.UFunc.time_ufunc_types('hypot')|
| 1450 |64.458`μs`|47.287`μs` `-26.64%`|47.031`μs` `-27.04%`|bench_core.CorrConv.time_correlate(50, 1000, 'same')|
| 1451 |318.956`μs`|260.797`μs` `-18.23%`|234.936`μs` `-26.34%`|bench_random.RNG.time_32bit('SFC64')|
| 1452 |548.835`μs`|412.062`μs` `-24.92%`|410.584`μs` `-25.19%`|bench_core.CorrConv.time_convolve(50, 10000, 'valid')|
| 1453 |190.849`μs`|173.030`μs` `-9.34%`|150.239`μs` `-21.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 2, 'd')|
| 1454 |13.109`μs`|10.606`μs` `-19.10%`|10.485`μs` `-20.02%`|bench_ufunc.CustomScalar.time_add_scalar2(<class 'numpy.float32'>)|
| 1455 |63.735`μs`|51.620`μs` `-19.01%`|50.979`μs` `-20.01%`|bench_core.CorrConv.time_convolve(50, 1000, 'full')|
| 1456 |736.749`μs`|596.859`μs` `-18.99%`|595.068`μs` `-19.23%`|bench_ma.UFunc.time_2d(False, False, 1000)|
| 1457 |122.605`μs`|101.372`μs` `-17.32%`|100.028`μs` `-18.41%`|bench_core.CorrConv.time_convolve(1000, 100, 'full')|
| 1458 |248.875`μs`|210.257`μs` `-15.52%`|208.502`μs` `-16.22%`|bench_ufunc.UFunc.time_ufunc_types('ldexp')|
| 1459 |171.953`μs`|159.287`μs` `-7.37%`|147.535`μs` `-14.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 4, 'f')|
| 1460 |740.847`μs`|727.864`μs` `-1.75%`|644.444`μs` `-13.01%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint8'>, 127])|
| 1461 |63.649`μs`|55.632`μs` `-12.60%`|55.543`μs` `-12.74%`|bench_ufunc_strides.AVX_ldexp.time_ufunc('f', 4)|
| 1462 |63.198`μs`|55.299`μs` `-12.50%`|55.171`μs` `-12.70%`|bench_ufunc_strides.AVX_ldexp.time_ufunc('f', 2)|
| 1463 |81.131`μs`|71.585`μs` `-11.77%`|71.008`μs` `-12.48%`|bench_function_base.Median.time_odd_small|
| 1464 |71.430`μs`|63.450`μs` `-11.17%`|62.664`μs` `-12.27%`|bench_scalar.ScalarMath.time_power_of_two('float32')|
| 1465 |741.085`μs`|737.840`μs` `-0.44%`|652.162`μs` `-12.00%`|bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint8'>, 127])|
| 1466 |30.309`μs`|26.953`μs` `-11.07%`|26.910`μs` `-11.21%`|bench_io.Copy.time_strided_assign('complex128')|
| 1467 |1.221`ms`|1.213`ms` `-0.63%`|1.085`ms` `-11.13%`|bench_ufunc.UFunc.time_ufunc_types('floor_divide')|
| 1468 |1.689`ms`|1.506`ms` `-10.82%`|1.502`ms` `-11.07%`|bench_shape_base.Block.time_3d(10, 'block')|
| 1469 |440.419`μs`|408.850`μs` `-7.17%`|393.115`μs` `-10.74%`|bench_indexing.Indexing.time_op('indexes_', ':,I', '=1')|
| 1470 |47.708`μs`|43.117`μs` `-9.62%`|42.657`μs` `-10.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 1, 'f')|
| 1471 |7.804`μs`|7.281`μs` `-6.71%`|7.002`μs` `-10.28%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'float32')|
| 1472 |6.204`μs`|5.590`μs` `-9.91%`|5.581`μs` `-10.05%`|bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), 0))|
| 1473 |166.994`μs`|160.412`μs` `-3.94%`|150.509`μs` `-9.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 2, 'd')|
| 1474 |1.083`μs`|1.035`μs` `-4.42%`|977.342`ns` `-9.78%`|bench_array_coercion.ArrayCoercionSmall.time_array(1)|
| 1475 |85.273`μs`|79.508`μs` `-6.76%`|77.008`μs` `-9.69%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 1, 'd')|
| 1476 |169.778`μs`|158.731`μs` `-6.51%`|153.395`μs` `-9.65%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 4, 'f')|
| 1477 |651.325`μs`|667.975`μs` `2.56%`|588.561`μs` `-9.64%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint8'>, 127])|
| 1478 |1.533`ms`|1.405`ms` `-8.33%`|1.386`ms` `-9.60%`|bench_ufunc.UFunc.time_ufunc_types('divmod')|
| 1479 |2.161`ms`|1.956`ms` `-9.49%`|1.954`ms` `-9.60%`|bench_lib.Nan.time_nanstd(200000, 0)|
| 1480 |1.361`ms`|1.257`ms` `-7.59%`|1.233`ms` `-9.37%`|bench_lib.Nan.time_nanprod(200000, 0.1)|
| 1481 |3.696`ms`|3.388`ms` `-8.33%`|3.351`ms` `-9.35%`|bench_lib.Nan.time_nanpercentile(200000, 0.1)|
| 1482 |997.269`μs`|932.884`μs` `-6.46%`|905.342`μs` `-9.22%`|bench_ufunc.UFunc.time_ufunc_types('rint')|
| 1483 |696.893`μs`|648.662`μs` `-6.92%`|633.475`μs` `-9.10%`|bench_function_base.Bincount.time_weights|
| 1484 |50.667`μs`|48.507`μs` `-4.26%`|46.210`μs` `-8.80%`|bench_function_base.Sort.time_argsort('merge', 'int64', ('sorted_block', 1000))|
| 1485 |40.874`μs`|38.517`μs` `-5.76%`|37.320`μs` `-8.69%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 1, 'd')|
| 1486 |8.917`μs`|8.203`μs` `-8.01%`|8.158`μs` `-8.51%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'float16')|
| 1487 |334.060`μs`|317.781`μs` `-4.87%`|305.856`μs` `-8.44%`|bench_ufunc.CustomInplace.time_float_add_temp|
| 1488 |176.672`μs`|163.981`μs` `-7.18%`|161.925`μs` `-8.35%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 4, 'd')|
| 1489 |854.640`μs`|786.686`μs` `-7.95%`|783.549`μs` `-8.32%`|bench_core.CorrConv.time_correlate(1000, 1000, 'same')|
| 1490 |10.131`μs`|9.655`μs` `-4.70%`|9.294`μs` `-8.26%`|bench_core.CorrConv.time_correlate(50, 100, 'full')|
| 1491 |46.233`μs`|43.367`μs` `-6.20%`|42.603`μs` `-7.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 1, 'f')|
| 1492 |163.150`μs`|154.575`μs` `-5.26%`|150.383`μs` `-7.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 2, 'd')|
| 1493 |165.116`μs`|154.649`μs` `-6.34%`|152.341`μs` `-7.74%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 4, 'f')|
| 1494 |32.841`μs`|33.345`μs` `1.54%`|30.415`μs` `-7.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 1, 'f')|
| 1495 |154.923`μs`|147.641`μs` `-4.70%`|143.568`μs` `-7.33%`|bench_linalg.Einsum.time_einsum_contig_outstride0(<class 'numpy.float64'>)|
| 1496 |2.650`μs`|2.683`μs` `1.24%`|2.456`μs` `-7.31%`|bench_array_coercion.ArrayCoercionSmall.time_array_no_copy(1)|
| 1497 |6.139`μs`|5.815`μs` `-5.28%`|5.705`μs` `-7.08%`|bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), axis=0, dtype=None))|
| 1498 |188.360`μs`|175.244`μs` `-6.96%`|175.061`μs` `-7.06%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 2, 'd')|
| 1499 |2.045`ms`|2.038`ms` `-0.36%`|1.901`ms` `-7.04%`|bench_random.Randint_dtype.time_randint_slow('uint64')|
| 1500 |123.976`μs`|124.001`μs` `0.02%`|115.385`μs` `-6.93%`|bench_ufunc.UFunc.time_ufunc_types('signbit')|
| 1501 |2.343`ms`|2.194`ms` `-6.38%`|2.182`ms` `-6.89%`|bench_lib.Nan.time_nanargmax(200000, 50.0)|
| 1502 |45.739`μs`|43.653`μs` `-4.56%`|42.590`μs` `-6.88%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'bool'>)|
| 1503 |555.010`μs`|556.137`μs` `0.20%`|516.955`μs` `-6.86%`|bench_random.Randint_dtype.time_randint_fast('uint64')|
| 1504 |11.184`μs`|10.537`μs` `-5.78%`|10.437`μs` `-6.68%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint8'>, 8)|
| 1505 |62.063`μs`|58.142`μs` `-6.32%`|57.933`μs` `-6.65%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 1, 'd')|
| 1506 |115.283`μs`|115.779`μs` `0.43%`|107.711`μs` `-6.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 1, 'd')|
| 1507 |116.177`μs`|108.986`μs` `-6.19%`|108.662`μs` `-6.47%`|bench_function_base.Sort.time_argsort('merge', 'float64', ('sorted_block', 100))|
| 1508 |1.591`ms`|1.631`ms` `2.55%`|1.488`ms` `-6.44%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int32', 10000)|
| 1509 |3.985`ms`|4.042`ms` `1.43%`|3.731`ms` `-6.37%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'numpy.int8'>)|
| 1510 |30.467`μs`|30.171`μs` `-0.97%`|28.532`μs` `-6.35%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 4, 'D')|
| 1511 |8.307`μs`|7.978`μs` `-3.96%`|7.784`μs` `-6.29%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'float16')|
| 1512 |180.659`μs`|177.913`μs` `-1.52%`|169.468`μs` `-6.19%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 4, 'd')|
| 1513 |45.681`μs`|44.314`μs` `-2.99%`|42.853`μs` `-6.19%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'bool'>)|
| 1514 |76.602`μs`|74.109`μs` `-3.25%`|72.035`μs` `-5.96%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'numpy.int8'>)|
| 1515 |13.991`μs`|13.357`μs` `-4.53%`|13.170`μs` `-5.86%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'int64')|
| 1516 |257.335`μs`|262.724`μs` `2.09%`|242.257`μs` `-5.86%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 4, 'd')|
| 1517 |1.503`ms`|1.424`ms` `-5.29%`|1.416`ms` `-5.81%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 1, 'd')|
| 1518 |52.502`μs`|49.727`μs` `-5.29%`|49.483`μs` `-5.75%`|bench_core.CorrConv.time_correlate(50, 1000, 'full')|
| 1519 |598.219`μs`|576.900`μs` `-3.56%`|563.900`μs` `-5.74%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 1, 'f')|
| 1520 |9.810`μs`|9.448`μs` `-3.69%`|9.249`μs` `-5.72%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'int64')|
| 1521 |14.460`μs`|13.748`μs` `-4.92%`|13.635`μs` `-5.71%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'int64')|
| 1522 |3.926`ms`|4.121`ms` `4.95%`|3.703`ms` `-5.70%`|bench_core.Temporaries.time_large2|
| 1523 |2.495`ms`|2.401`ms` `-3.77%`|2.353`ms` `-5.69%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'bool'>)|
| 1524 |42.687`μs`|40.321`μs` `-5.54%`|40.276`μs` `-5.65%`|bench_ufunc.UFunc.time_ufunc_types('bitwise_and')|
| 1525 |11.717`μs`|11.255`μs` `-3.94%`|11.063`μs` `-5.58%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'float16')|
| 1526 |460.496`μs`|441.344`μs` `-4.16%`|434.844`μs` `-5.57%`|bench_function_base.Sort.time_argsort('heap', 'int64', ('ordered',))|
| 1527 |21.800`μs`|20.635`μs` `-5.34%`|20.599`μs` `-5.51%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'complex128')|
| 1528 |614.873`μs`|622.594`μs` `1.26%`|581.005`μs` `-5.51%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'int16')|
| 1529 |135.805`μs`|133.224`μs` `-1.90%`|128.375`μs` `-5.47%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 2, 'd')|
| 1530 |497.055`μs`|495.874`μs` `-0.24%`|470.421`μs` `-5.36%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'complex64')|
| 1531 |37.569`μs`|38.952`μs` `3.68%`|35.600`μs` `-5.24%`|bench_ma.UFunc.time_1d(False, False, 10)|
| 1532 |1.738`μs`|1.673`μs` `-3.75%`|1.647`μs` `-5.23%`|bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'bool'>)|
| 1533 |1.101`μs`|1.093`μs` `-0.69%`|1.044`μs` `-5.18%`|bench_array_coercion.ArrayCoercionSmall.time_array(array([5]))|
| 1534 |4.205`μs`|4.077`μs` `-3.06%`|3.990`μs` `-5.13%`|bench_itemselection.PutMask.time_sparse(False, 'int64')|
| 1535 |9.630`μs`|9.299`μs` `-3.44%`|9.137`μs` `-5.12%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int8'>, -43)|
| 1536 |8.414`μs`|8.526`μs` `1.33%`|7.986`μs` `-5.09%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'int16')|
| 1537 |14.576`μs`|14.213`μs` `-2.49%`|13.866`μs` `-4.87%`|bench_ufunc.CustomScalar.time_divide_scalar2_inplace(<class 'numpy.float32'>)|
| 1538 |143.834`μs`|139.875`μs` `-2.75%`|136.856`μs` `-4.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 2, 'f')|
| 1539 |62.405`μs`|61.921`μs` `-0.78%`|59.378`μs` `-4.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 2, 'f')|
| 1540 |5.910`μs`|5.725`μs` `-3.14%`|5.626`μs` `-4.80%`|bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), axis=0))|
| 1541 |21.904`μs`|21.382`μs` `-2.39%`|20.852`μs` `-4.80%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'complex128')|
| 1542 |6.509`ms`|6.295`ms` `-3.29%`|6.198`ms` `-4.79%`|bench_ufunc.UFunc.time_ufunc_types('arccos')|
| 1543 |424.950`μs`|406.677`μs` `-4.30%`|404.604`μs` `-4.79%`|bench_shape_base.Block2D.time_block2d((512, 512), 'uint8', (4, 4))|
| 1544 |75.519`μs`|73.670`μs` `-2.45%`|71.944`μs` `-4.73%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 4, 'f')|
| 1545 |655.159`μs`|667.381`μs` `1.87%`|624.623`μs` `-4.66%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint8'>, 127])|
| 1546 |35.628`μs`|34.840`μs` `-2.21%`|33.970`μs` `-4.65%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 1, 'f')|
| 1547 |57.715`μs`|61.931`μs` `7.30%`|55.030`μs` `-4.65%`|bench_ufunc_strides.AVX_ldexp.time_ufunc('f', 1)|
| 1548 |506.032`μs`|489.955`μs` `-3.18%`|482.505`μs` `-4.65%`|bench_ufunc.UFunc.time_ufunc_types('floor')|
| 1549 |91.925`μs`|90.858`μs` `-1.16%`|87.662`μs` `-4.64%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'numpy.int64'>)|
| 1550 |143.176`μs`|138.914`μs` `-2.98%`|136.608`μs` `-4.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 2, 'f')|
| 1551 |7.567`μs`|7.367`μs` `-2.64%`|7.221`μs` `-4.57%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'float32')|
| 1552 |351.536`μs`|344.469`μs` `-2.01%`|335.584`μs` `-4.54%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint32'>, 1024])|
| 1553 |31.405`μs`|30.216`μs` `-3.79%`|29.983`μs` `-4.53%`|bench_lib.Nan.time_nancumsum(200, 0)|
| 1554 |667.544`μs`|652.350`μs` `-2.28%`|637.443`μs` `-4.51%`|bench_ufunc.UFunc.time_ufunc_types('heaviside')|
| 1555 |958.200`μs`|924.425`μs` `-3.52%`|915.145`μs` `-4.49%`|bench_io.Copy.time_memcpy_large_out_of_place('int8')|
| 1556 |75.194`μs`|75.528`μs` `0.44%`|71.871`μs` `-4.42%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'numpy.int16'>)|
| 1557 |45.850`μs`|43.861`μs` `-4.34%`|43.831`μs` `-4.40%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 1, 'f')|
| 1558 |19.944`μs`|19.823`μs` `-0.61%`|19.077`μs` `-4.35%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'float64')|
| 1559 |705.540`μs`|705.757`μs` `0.03%`|675.273`μs` `-4.29%`|bench_function_base.Histogram1D.time_small_coverage|
| 1560 |3.434`ms`|3.566`ms` `3.82%`|3.288`ms` `-4.26%`|bench_lib.Nan.time_nanmedian(200000, 2.0)|
| 1561 |158.079`μs`|153.184`μs` `-3.10%`|151.408`μs` `-4.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 4, 'd')|
| 1562 |5.167`μs`|4.988`μs` `-3.45%`|4.952`μs` `-4.16%`|bench_core.Core.time_ones_100|
| 1563 |13.483`μs`|13.228`μs` `-1.89%`|12.924`μs` `-4.14%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'complex128')|
| 1564 |191.974`μs`|261.730`μs` `36.34%`|184.049`μs` `-4.13%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 4, 'd')|
| 1565 |614.301`μs`|595.190`μs` `-3.11%`|589.032`μs` `-4.11%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 4, 'f')|
| 1566 |22.482`μs`|22.357`μs` `-0.56%`|21.558`μs` `-4.11%`|bench_io.Copy.time_strided_copy('complex128')|
| 1567 |383.567`ns`|389.719`ns` `1.60%`|367.815`ns` `-4.11%`|bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray(array([5]))|
| 1568 |64.800`μs`|67.208`μs` `3.72%`|62.152`μs` `-4.09%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 2, 'd')|
| 1569 |3.832`μs`|3.721`μs` `-2.90%`|3.677`μs` `-4.05%`|bench_itemselection.PutMask.time_dense(True, 'complex64')|
| 1570 |21.764`μs`|22.054`μs` `1.33%`|20.889`μs` `-4.02%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'longfloat')|
| 1571 |65.164`μs`|63.191`μs` `-3.03%`|62.550`μs` `-4.01%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 2, 'd')|
| 1572 |11.791`μs`|11.541`μs` `-2.12%`|11.319`μs` `-4.00%`|bench_core.CorrConv.time_convolve(1000, 1000, 'valid')|
| 1573 |51.987`μs`|50.812`μs` `-2.26%`|49.920`μs` `-3.98%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 2, 'f')|
| 1574 |164.573`μs`|165.037`μs` `0.28%`|158.058`μs` `-3.96%`|bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'numpy.int32'>)|
| 1575 |1.309`ms`|1.310`ms` `0.11%`|1.257`ms` `-3.95%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'numpy.int8'>)|
| 1576 |55.781`μs`|53.891`μs` `-3.39%`|53.581`μs` `-3.94%`|bench_lib.Nan.time_nanargmax(200, 90.0)|
| 1577 |1.353`μs`|1.348`μs` `-0.36%`|1.299`μs` `-3.94%`|bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs(1)|
| 1578 |10.371`μs`|10.391`μs` `0.19%`|9.963`μs` `-3.94%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'float32')|
| 1579 |28.833`μs`|28.460`μs` `-1.29%`|27.713`μs` `-3.89%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 4, 'D')|
| 1580 |554.800`μs`|558.847`μs` `0.73%`|533.255`μs` `-3.88%`|bench_linalg.Linalg.time_op('det', 'complex64')|
| 1581 |44.500`μs`|45.116`μs` `1.38%`|42.778`μs` `-3.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 1, 'f')|
| 1582 |41.303`μs`|41.898`μs` `1.44%`|39.709`μs` `-3.86%`|bench_ufunc.UFunc.time_ufunc_types('bitwise_or')|
| 1583 |268.273`μs`|263.574`μs` `-1.75%`|257.965`μs` `-3.84%`|bench_ufunc.CustomInplace.time_char_or_temp|
| 1584 |114.300`μs`|113.582`μs` `-0.63%`|109.933`μs` `-3.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 4, 'f')|
| 1585 |11.905`μs`|11.475`μs` `-3.61%`|11.453`μs` `-3.79%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint16'>, 43)|
| 1586 |506.042`μs`|499.300`μs` `-1.33%`|487.005`μs` `-3.76%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 2, 'f')|
| 1587 |615.663`μs`|596.700`μs` `-3.08%`|592.506`μs` `-3.76%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 4, 'f')|
| 1588 |56.979`μs`|56.142`μs` `-1.47%`|54.846`μs` `-3.74%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 2, 'f')|
| 1589 |2.810`ms`|2.711`ms` `-3.53%`|2.706`ms` `-3.73%`|bench_lib.Nan.time_nanmedian(200000, 0.1)|
| 1590 |10.394`ms`|10.094`ms` `-2.89%`|10.007`ms` `-3.72%`|bench_core.CorrConv.time_correlate(1000, 10000, 'same')|
| 1591 |51.902`μs`|50.675`μs` `-2.36%`|49.973`μs` `-3.72%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'complex256')|
| 1592 |61.472`μs`|59.995`μs` `-2.40%`|59.202`μs` `-3.69%`|bench_function_base.Sort.time_sort('quick', 'int16', ('ordered',))|
| 1593 |4.810`μs`|4.743`μs` `-1.41%`|4.634`μs` `-3.67%`|bench_itemselection.PutMask.time_dense(False, 'longfloat')|
| 1594 |156.689`μs`|155.476`μs` `-0.77%`|150.943`μs` `-3.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 4, 'f')|
| 1595 |525.129`μs`|523.119`μs` `-0.38%`|505.940`μs` `-3.65%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 4, 'f')|
| 1596 |181.109`μs`|176.103`μs` `-2.76%`|174.509`μs` `-3.64%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 2, 'd')|
| 1597 |316.976`μs`|313.091`μs` `-1.23%`|305.473`μs` `-3.63%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint64'>, 2047])|
| 1598 |13.503`μs`|13.310`μs` `-1.43%`|13.013`μs` `-3.63%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'longfloat')|
| 1599 |98.620`μs`|96.075`μs` `-2.58%`|95.044`μs` `-3.63%`|bench_function_base.Sort.time_argsort('quick', 'int64', ('reversed',))|
| 1600 |15.679`μs`|15.344`μs` `-2.14%`|15.114`μs` `-3.61%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float64', 10)|
| 1601 |9.497`μs`|9.315`μs` `-1.91%`|9.154`μs` `-3.60%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int8'>, 43)|
| 1602 |17.216`μs`|17.716`μs` `2.90%`|16.598`μs` `-3.59%`|bench_core.Core.time_array_l|
| 1603 |146.395`μs`|142.729`μs` `-2.50%`|141.224`μs` `-3.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 2, 'f')|
| 1604 |44.938`μs`|44.208`μs` `-1.62%`|43.357`μs` `-3.52%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 1, 'f')|
| 1605 |14.205`μs`|14.172`μs` `-0.23%`|13.709`μs` `-3.50%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'complex64')|
| 1606 |446.736`μs`|443.692`μs` `-0.68%`|431.150`μs` `-3.49%`|bench_linalg.Linalg.time_op('det', 'complex128')|
| 1607 |11.061`μs`|10.857`μs` `-1.85%`|10.676`μs` `-3.48%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'int16')|
| 1608 |1.676`ms`|1.675`ms` `-0.03%`|1.617`ms` `-3.48%`|bench_random.Randint.time_randint_slow|
| 1609 |382.372`ns`|390.238`ns` `2.06%`|369.257`ns` `-3.43%`|bench_array_coercion.ArrayCoercionSmall.time_asarray(array([5]))|
| 1610 |10.613`μs`|10.841`μs` `2.15%`|10.250`μs` `-3.42%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'float32')|
| 1611 |5.300`μs`|5.192`μs` `-2.04%`|5.120`μs` `-3.39%`|bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), axis=0, dtype=None, out=array(0.)))|
| 1612 |932.684`μs`|918.884`μs` `-1.48%`|901.175`μs` `-3.38%`|bench_ufunc.UFunc.time_ufunc_types('fmax')|
| 1613 |108.495`μs`|105.601`μs` `-2.67%`|104.839`μs` `-3.37%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 2, 'd')|
| 1614 |2.705`μs`|2.634`μs` `-2.63%`|2.614`μs` `-3.37%`|bench_core.Core.time_array_l1|
| 1615 |10.855`μs`|10.564`μs` `-2.69%`|10.490`μs` `-3.37%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'int32')|
| 1616 |877.670`μs`|849.258`μs` `-3.24%`|848.175`μs` `-3.36%`|bench_ufunc.UFunc.time_ufunc_types('subtract')|
| 1617 |1.436`ms`|1.418`ms` `-1.25%`|1.388`ms` `-3.31%`|bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'numpy.int64'>)|
| 1618 |43.903`μs`|44.292`μs` `0.89%`|42.455`μs` `-3.30%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 1, 'f')|
| 1619 |14.223`μs`|14.220`μs` `-0.02%`|13.754`μs` `-3.29%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'int32')|
| 1620 |52.232`μs`|51.606`μs` `-1.20%`|50.514`μs` `-3.29%`|bench_indexing.ScalarIndexing.time_assign_cast(1)|
| 1621 |1.304`ms`|1.278`ms` `-1.97%`|1.261`ms` `-3.28%`|bench_lib.Nan.time_nanargmin(200000, 2.0)|
| 1622 |78.317`μs`|78.578`μs` `0.33%`|75.756`μs` `-3.27%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 1, 'd')|
| 1623 |30.761`μs`|32.307`μs` `5.03%`|29.755`μs` `-3.27%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'longfloat')|
| 1624 |21.612`μs`|21.135`μs` `-2.21%`|20.908`μs` `-3.26%`|bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'str'>)|
| 1625 |78.488`μs`|77.850`μs` `-0.81%`|75.937`μs` `-3.25%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 4, 'f')|
| 1626 |35.091`μs`|34.333`μs` `-2.16%`|33.952`μs` `-3.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 1, 'f')|
| 1627 |4.033`μs`|4.234`μs` `4.99%`|3.902`μs` `-3.24%`|bench_itemselection.PutMask.time_sparse(False, 'longfloat')|
| 1628 |14.135`μs`|14.074`μs` `-0.43%`|13.680`μs` `-3.22%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'complex64')|
| 1629 |487.947`μs`|500.027`μs` `2.48%`|472.275`μs` `-3.21%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'float64')|
| 1630 |14.451`μs`|14.349`μs` `-0.70%`|13.988`μs` `-3.20%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'int32')|
| 1631 |69.595`μs`|68.445`μs` `-1.65%`|67.370`μs` `-3.20%`|bench_scalar.ScalarMath.time_power_of_two('float16')|
| 1632 |146.933`μs`|147.229`μs` `0.20%`|142.272`μs` `-3.17%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 2, 'f')|
| 1633 |5.188`μs`|5.308`μs` `2.31%`|5.024`μs` `-3.16%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'int16')|
| 1634 |2.192`ms`|2.133`ms` `-2.69%`|2.123`ms` `-3.15%`|bench_lib.Nan.time_nansum(200000, 50.0)|
| 1635 |10.638`μs`|10.381`μs` `-2.41%`|10.303`μs` `-3.15%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'float32')|
| 1636 |55.436`μs`|54.724`μs` `-1.28%`|53.701`μs` `-3.13%`|bench_ufunc.CustomInplace.time_float_add|
| 1637 |5.174`μs`|5.356`μs` `3.53%`|5.012`μs` `-3.12%`|bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), 0, None, array(0.)))|
| 1638 |103.776`μs`|101.119`μs` `-2.56%`|100.544`μs` `-3.11%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 2, 'd')|
| 1639 |44.267`ms`|43.052`ms` `-2.75%`|42.893`ms` `-3.10%`|bench_records.Records.time_fromstring_formats_as_string|
| 1640 |2.800`μs`|2.793`μs` `-0.23%`|2.713`μs` `-3.10%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray([1])|
| 1641 |643.512`μs`|629.153`μs` `-2.23%`|623.568`μs` `-3.10%`|bench_ufunc.UFunc.time_ufunc_types('logaddexp2')|
| 1642 |902.184`μs`|876.675`μs` `-2.83%`|874.393`μs` `-3.08%`|bench_ufunc.UFunc.time_ufunc_types('maximum')|
| 1643 |587.534`μs`|570.505`μs` `-2.90%`|569.453`μs` `-3.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 1, 'f')|
| 1644 |5.787`μs`|5.687`μs` `-1.74%`|5.610`μs` `-3.07%`|bench_array_coercion.ArrayCoercionSmall.time_array_subok(range(0, 3))|
| 1645 |9.711`μs`|9.597`μs` `-1.17%`|9.413`μs` `-3.07%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'int64')|
| 1646 |72.135`μs`|70.575`μs` `-2.16%`|69.921`μs` `-3.07%`|bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'bool'>)|
| 1647 |81.667`μs`|83.636`μs` `2.41%`|79.165`μs` `-3.06%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 1, 'd')|
| 1648 |7.278`μs`|7.313`μs` `0.48%`|7.055`μs` `-3.06%`|bench_io.Copy.time_strided_assign('float64')|
| 1649 |144.802`μs`|141.867`μs` `-2.03%`|140.380`μs` `-3.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 4, 'f')|
| 1650 |1.386`ms`|1.347`ms` `-2.82%`|1.344`ms` `-3.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 4, 'd')|
| 1651 |7.372`μs`|7.255`μs` `-1.60%`|7.150`μs` `-3.01%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'float32')|
| 1652 |41.059`μs`|40.030`μs` `-2.51%`|39.825`μs` `-3.01%`|bench_lib.Nan.time_nanprod(200, 90.0)|
| 1653 |6.009`μs`|5.879`μs` `-2.16%`|5.829`μs` `-3.00%`|bench_reduce.AnyAll.time_any_fast|
| 1654 |127.318`μs`|125.031`μs` `-1.80%`|123.516`μs` `-2.99%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 4, 'd')|
| 1655 |416.815`μs`|404.812`μs` `-2.88%`|404.388`μs` `-2.98%`|bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'object'>)|
| 1656 |13.380`μs`|13.494`μs` `0.85%`|12.982`μs` `-2.97%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'float64')|
| 1657 |789.922`μs`|774.829`μs` `-1.91%`|766.436`μs` `-2.97%`|bench_function_base.Sort.time_argsort('heap', 'int64', ('random',))|
| 1658 |54.628`μs`|53.548`μs` `-1.98%`|53.013`μs` `-2.96%`|bench_lib.Nan.time_nanargmin(200, 2.0)|
| 1659 |79.744`μs`|78.344`μs` `-1.76%`|77.386`μs` `-2.96%`|bench_core.Core.time_diagflat_l50_l50|
| 1660 |4.178`ms`|4.056`ms` `-2.92%`|4.054`ms` `-2.95%`|bench_lib.Nan.time_nanstd(200000, 50.0)|
| 1661 |4.381`μs`|4.539`μs` `3.60%`|4.252`μs` `-2.95%`|bench_core.CorrConv.time_correlate(50, 10, 'same')|
| 1662 |21.954`μs`|21.912`μs` `-0.19%`|21.308`μs` `-2.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 1, 'f')|
| 1663 |118.246`μs`|119.690`μs` `1.22%`|114.773`μs` `-2.94%`|bench_function_base.Sort.time_argsort('merge', 'int16', ('sorted_block', 10))|
| 1664 |19.911`μs`|19.503`μs` `-2.05%`|19.329`μs` `-2.92%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'int64')|
| 1665 |954.060`μs`|944.967`μs` `-0.95%`|926.217`μs` `-2.92%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 4, 'f')|
| 1666 |4.395`μs`|4.386`μs` `-0.21%`|4.267`μs` `-2.92%`|bench_array_coercion.ArrayCoercionSmall.time_array_subok([1])|
| 1667 |51.161`μs`|51.145`μs` `-0.03%`|49.669`μs` `-2.92%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 2, 'f')|
| 1668 |141.363`μs`|138.551`μs` `-1.99%`|137.261`μs` `-2.90%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 1, 'f')|
| 1669 |8.081`μs`|8.495`μs` `5.12%`|7.847`μs` `-2.89%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'int16')|
| 1670 |5.784`μs`|5.699`μs` `-1.47%`|5.618`μs` `-2.88%`|bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype(range(0, 3))|
| 1671 |13.799`μs`|13.715`μs` `-0.61%`|13.402`μs` `-2.88%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'complex64')|
| 1672 |341.506`μs`|338.648`μs` `-0.84%`|331.686`μs` `-2.88%`|bench_io.LoadtxtReadUint64Integers.time_read_uint64_neg_values(1000)|
| 1673 |2.803`μs`|2.779`μs` `-0.87%`|2.723`μs` `-2.88%`|bench_array_coercion.ArrayCoercionSmall.time_asarray([1])|
| 1674 |5.068`μs`|5.092`μs` `0.48%`|4.923`μs` `-2.87%`|bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), out=array(0.)))|
| 1675 |78.516`μs`|78.908`μs` `0.50%`|76.267`μs` `-2.86%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 1, 'd')|
| 1676 |99.406`μs`|97.861`μs` `-1.55%`|96.565`μs` `-2.86%`|bench_function_base.Sort.time_sort('merge', 'int64', ('sorted_block', 10))|
| 1677 |91.129`μs`|90.280`μs` `-0.93%`|88.524`μs` `-2.86%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 2, 'd')|
| 1678 |10.140`μs`|10.376`μs` `2.33%`|9.852`μs` `-2.85%`|bench_core.CorrConv.time_convolve(50, 10, 'same')|
| 1679 |49.674`μs`|48.928`μs` `-1.50%`|48.263`μs` `-2.84%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 4, 'f')|
| 1680 |505.587`μs`|492.596`μs` `-2.57%`|491.255`μs` `-2.83%`|bench_function_base.Sort.time_sort('heap', 'int64', ('reversed',))|
| 1681 |9.708`μs`|9.556`μs` `-1.56%`|9.433`μs` `-2.83%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'float64')|
| 1682 |65.790`μs`|64.860`μs` `-1.41%`|63.943`μs` `-2.81%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 2, 'd')|
| 1683 |499.901`μs`|497.232`μs` `-0.53%`|485.914`μs` `-2.80%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 2, 'f')|
| 1684 |38.996`μs`|38.418`μs` `-1.48%`|37.906`μs` `-2.79%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 2, 'f')|
| 1685 |9.694`μs`|9.749`μs` `0.57%`|9.424`μs` `-2.79%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'float32')|
| 1686 |90.554`μs`|92.562`μs` `2.22%`|88.034`μs` `-2.78%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'numpy.int64'>)|
| 1687 |21.398`μs`|21.510`μs` `0.52%`|20.803`μs` `-2.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 1, 'f')|
| 1688 |65.348`μs`|63.828`μs` `-2.33%`|63.537`μs` `-2.77%`|bench_ufunc.CustomInplace.time_double_add|
| 1689 |58.863`μs`|59.365`μs` `0.85%`|57.234`μs` `-2.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 4, 'f')|
| 1690 |103.680`μs`|100.939`μs` `-2.64%`|100.810`μs` `-2.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 2, 'd')|
| 1691 |125.931`μs`|124.254`μs` `-1.33%`|122.446`μs` `-2.77%`|bench_function_base.Sort.time_argsort('merge', 'int64', ('sorted_block', 10))|
| 1692 |1.092`ms`|1.151`ms` `5.36%`|1.062`ms` `-2.77%`|bench_core.VarComplex.time_var(100000)|
| 1693 |244.219`μs`|239.679`μs` `-1.86%`|237.512`μs` `-2.75%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 4, 'd')|
| 1694 |13.071`μs`|14.382`μs` `10.03%`|12.713`μs` `-2.74%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'int64')|
| 1695 |1.525`ms`|1.642`ms` `7.68%`|1.484`ms` `-2.74%`|bench_lib.Nan.time_nancumsum(200000, 0)|
| 1696 |9.491`μs`|9.400`μs` `-0.96%`|9.234`μs` `-2.71%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int8'>, 8)|
| 1697 |394.612`μs`|385.581`μs` `-2.29%`|383.946`μs` `-2.70%`|bench_shape_base.Block.time_no_lists(100)|
| 1698 |14.513`μs`|14.287`μs` `-1.56%`|14.122`μs` `-2.69%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int32'>, -8)|
| 1699 |143.208`μs`|140.670`μs` `-1.77%`|139.368`μs` `-2.68%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 1, 'f')|
| 1700 |3.597`μs`|3.554`μs` `-1.22%`|3.501`μs` `-2.68%`|bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'numpy.int16'>)|
| 1701 |2.282`μs`|2.308`μs` `1.14%`|2.221`μs` `-2.66%`|bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg(5)|
| 1702 |2.076`ms`|2.067`ms` `-0.45%`|2.021`ms` `-2.66%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 4, 'f')|
| 1703 |146.399`μs`|144.896`μs` `-1.03%`|142.521`μs` `-2.65%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 1, 'd')|
| 1704 |150.626`μs`|163.548`μs` `8.58%`|146.662`μs` `-2.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 4, 'f')|
| 1705 |49.019`μs`|48.967`μs` `-0.11%`|47.734`μs` `-2.62%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 2, 'f')|
| 1706 |315.425`μs`|314.457`μs` `-0.31%`|307.174`μs` `-2.62%`|bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint64'>, 1535])|
| 1707 |644.919`μs`|651.569`μs` `1.03%`|628.065`μs` `-2.61%`|bench_function_base.Sort.time_argsort('heap', 'int64', ('sorted_block', 10))|
| 1708 |141.826`μs`|140.670`μs` `-0.82%`|138.122`μs` `-2.61%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 2, 'f')|
| 1709 |16.873`ms`|16.863`ms` `-0.06%`|16.433`ms` `-2.61%`|bench_indexing.IndexingSeparate.time_mmap_fancy_indexing|
| 1710 |40.478`μs`|40.017`μs` `-1.14%`|39.427`μs` `-2.60%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 1, 'd')|
| 1711 |13.873`μs`|13.759`μs` `-0.83%`|13.515`μs` `-2.58%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'int32')|
| 1712 |39.356`μs`|39.225`μs` `-0.33%`|38.350`μs` `-2.56%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 1, 'd')|
| 1713 |59.220`μs`|58.186`μs` `-1.75%`|57.710`μs` `-2.55%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 4, 'f')|
| 1714 |102.033`μs`|99.531`μs` `-2.45%`|99.433`μs` `-2.55%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 2, 'd')|
| 1715 |27.440`μs`|27.113`μs` `-1.19%`|26.745`μs` `-2.53%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int64', 100)|
| 1716 |1.243`ms`|1.217`ms` `-2.11%`|1.212`ms` `-2.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 2, 'd')|
| 1717 |21.029`μs`|20.764`μs` `-1.26%`|20.499`μs` `-2.52%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'complex128')|
| 1718 |19.209`μs`|19.154`μs` `-0.29%`|18.727`μs` `-2.51%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'complex64')|
| 1719 |1.090`ms`|1.074`ms` `-1.47%`|1.063`ms` `-2.50%`|bench_lib.Nan.time_nansum(200000, 0)|
| 1720 |542.085`μs`|537.180`μs` `-0.90%`|528.655`μs` `-2.48%`|bench_function_base.Sort.time_sort('heap', 'int16', ('sorted_block', 100))|
| 1721 |9.818`μs`|9.798`μs` `-0.21%`|9.577`μs` `-2.46%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'int32')|
| 1722 |155.180`μs`|171.008`μs` `10.20%`|151.366`μs` `-2.46%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 2, 'd')|
| 1723 |4.425`μs`|4.350`μs` `-1.68%`|4.316`μs` `-2.46%`|bench_itemselection.PutMask.time_dense(False, 'int64')|
| 1724 |1.749`ms`|1.715`ms` `-1.95%`|1.706`ms` `-2.45%`|bench_lib.Nan.time_nanprod(200000, 90.0)|
| 1725 |266.595`μs`|262.860`μs` `-1.40%`|260.088`μs` `-2.44%`|bench_core.CorrConv.time_convolve(100000, 10, 'same')|
| 1726 |8.908`μs`|8.783`μs` `-1.40%`|8.691`μs` `-2.44%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'float16')|
| 1727 |13.731`μs`|13.848`μs` `0.85%`|13.398`μs` `-2.42%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'float32')|
| 1728 |18.510`μs`|18.080`μs` `-2.32%`|18.063`μs` `-2.42%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'complex64')|
| 1729 |1.213`ms`|1.214`ms` `0.12%`|1.184`ms` `-2.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 1, 'd')|
| 1730 |36.340`μs`|35.966`μs` `-1.03%`|35.463`μs` `-2.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 1, 'f')|
| 1731 |11.497`μs`|11.523`μs` `0.23%`|11.220`μs` `-2.41%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'float16')|
| 1732 |8.935`μs`|8.809`μs` `-1.41%`|8.720`μs` `-2.41%`|bench_io.Copy.time_memcpy('float64')|
| 1733 |96.931`μs`|94.981`μs` `-2.01%`|94.610`μs` `-2.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 4, 'f')|
| 1734 |2.318`ms`|2.296`ms` `-0.95%`|2.263`ms` `-2.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 1, 'd')|
| 1735 |5.413`μs`|5.598`μs` `3.42%`|5.284`μs` `-2.38%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'float16')|
| 1736 |170.916`μs`|169.330`μs` `-0.93%`|166.854`μs` `-2.38%`|bench_function_base.Sort.time_argsort('merge', 'float64', ('sorted_block', 10))|
| 1737 |14.252`μs`|14.008`μs` `-1.71%`|13.913`μs` `-2.38%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'float64')|
| 1738 |1.640`ms`|1.605`ms` `-2.14%`|1.601`ms` `-2.37%`|bench_core.Core.time_triu_indices_500|
| 1739 |4.037`μs`|4.019`μs` `-0.44%`|3.941`μs` `-2.37%`|bench_itemselection.PutMask.time_sparse(False, 'float16')|
| 1740 |9.520`ms`|9.387`ms` `-1.40%`|9.296`ms` `-2.36%`|bench_core.CorrConv.time_convolve(1000, 10000, 'valid')|
| 1741 |586.812`μs`|580.644`μs` `-1.05%`|573.084`μs` `-2.34%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 2, 'f')|
| 1742 |206.787`μs`|206.776`μs` `-0.01%`|201.954`μs` `-2.34%`|bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'object'>)|
| 1743 |54.957`μs`|53.934`μs` `-1.86%`|53.675`μs` `-2.33%`|bench_lib.Nan.time_nanargmax(200, 50.0)|
| 1744 |1.769`ms`|1.751`ms` `-1.00%`|1.728`ms` `-2.33%`|bench_ufunc.UFunc.time_ufunc_types('sqrt')|
| 1745 |13.973`μs`|13.734`μs` `-1.71%`|13.647`μs` `-2.33%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'float64')|
| 1746 |3.332`ms`|3.262`ms` `-2.08%`|3.254`ms` `-2.33%`|bench_ufunc.UFunc.time_ufunc_types('log')|
| 1747 |13.906`μs`|13.934`μs` `0.20%`|13.584`μs` `-2.32%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'int64')|
| 1748 |1.202`ms`|1.194`ms` `-0.72%`|1.174`ms` `-2.31%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 1, 'f')|
| 1749 |122.711`μs`|122.665`μs` `-0.04%`|119.875`μs` `-2.31%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 4, 'd')|
| 1750 |19.597`μs`|19.455`μs` `-0.72%`|19.148`μs` `-2.29%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'numpy.int8'>)|
| 1751 |1.806`ms`|1.777`ms` `-1.58%`|1.765`ms` `-2.29%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 4, 'f')|
| 1752 |98.400`μs`|97.596`μs` `-0.82%`|96.156`μs` `-2.28%`|bench_core.CorrConv.time_convolve(1000, 100, 'same')|
| 1753 |147.200`μs`|144.703`μs` `-1.70%`|143.846`μs` `-2.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 1, 'd')|
| 1754 |64.972`μs`|65.998`μs` `1.58%`|63.492`μs` `-2.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 4, 'f')|
| 1755 |15.369`μs`|15.448`μs` `0.51%`|15.019`μs` `-2.28%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'bool'>)|
| 1756 |1.191`ms`|1.231`ms` `3.38%`|1.164`ms` `-2.27%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 4, 'd')|
| 1757 |30.719`μs`|30.196`μs` `-1.70%`|30.023`μs` `-2.26%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'complex128')|
| 1758 |13.145`μs`|13.065`μs` `-0.61%`|12.847`μs` `-2.26%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'complex64')|
| 1759 |109.011`μs`|107.753`μs` `-1.15%`|106.558`μs` `-2.25%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 4, 'd')|
| 1760 |107.358`μs`|106.424`μs` `-0.87%`|104.945`μs` `-2.25%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 2, 'f')|
| 1761 |2.028`ms`|2.083`ms` `2.74%`|1.982`ms` `-2.24%`|bench_lib.Nan.time_nancumprod(200000, 90.0)|
| 1762 |1.568`ms`|1.540`ms` `-1.85%`|1.533`ms` `-2.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 4, 'd')|
| 1763 |819.730`μs`|812.508`μs` `-0.88%`|801.365`μs` `-2.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 2, 'd')|
| 1764 |2.247`ms`|2.289`ms` `1.89%`|2.196`ms` `-2.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 1, 'd')|
| 1765 |415.986`μs`|432.927`μs` `4.07%`|406.696`μs` `-2.23%`|bench_indexing.Indexing.time_op('indexes_rand_', ':,I', '=1')|
| 1766 |9.939`ms`|9.767`ms` `-1.74%`|9.718`ms` `-2.22%`|bench_ufunc.Broadcast.time_broadcast|
| 1767 |46.442`μs`|48.696`μs` `4.85%`|45.411`μs` `-2.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 1, 'f')|
| 1768 |3.032`ms`|2.984`ms` `-1.60%`|2.965`ms` `-2.21%`|bench_io.LoadtxtCSVComments.time_comment_loadtxt_csv(10000)|
| 1769 |735.511`ns`|722.455`ns` `-1.78%`|719.348`ns` `-2.20%`|bench_core.Core.time_array_1|
| 1770 |139.003`μs`|138.564`μs` `-0.32%`|135.956`μs` `-2.19%`|bench_function_base.Sort.time_sort('merge', 'float64', ('sorted_block', 10))|
| 1771 |18.408`μs`|18.381`μs` `-0.14%`|18.005`μs` `-2.19%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'float64')|
| 1772 |813.746`μs`|804.392`μs` `-1.15%`|795.969`μs` `-2.18%`|bench_indexing.Indexing.time_op('indexes_', 'I', '')|
| 1773 |281.339`μs`|276.365`μs` `-1.77%`|275.208`μs` `-2.18%`|bench_lib.Nan.time_nanpercentile(200, 0.1)|
| 1774 |815.438`μs`|815.662`μs` `0.03%`|797.700`μs` `-2.18%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'complex64')|
| 1775 |363.067`μs`|356.969`μs` `-1.68%`|355.176`μs` `-2.17%`|bench_core.Core.time_array_float_l1000|
| 1776 |21.594`μs`|21.364`μs` `-1.07%`|21.125`μs` `-2.17%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'complex256')|
| 1777 |3.624`μs`|3.583`μs` `-1.13%`|3.545`μs` `-2.17%`|bench_itemselection.PutMask.time_sparse(True, 'complex128')|
| 1778 |72.345`μs`|72.329`μs` `-0.02%`|70.781`μs` `-2.16%`|bench_core.Core.time_diagflat_l100|
| 1779 |1.972`ms`|1.977`ms` `0.24%`|1.930`ms` `-2.16%`|bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint32', (4, 4))|
| 1780 |1.337`ms`|1.353`ms` `1.20%`|1.308`ms` `-2.16%`|bench_lib.Nan.time_nanprod(200000, 2.0)|
| 1781 |621.035`μs`|620.300`μs` `-0.12%`|607.653`μs` `-2.15%`|bench_function_base.Sort.time_sort('heap', 'int64', ('sorted_block', 10))|
| 1782 |10.722`μs`|10.959`μs` `2.21%`|10.492`μs` `-2.15%`|bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'numpy.int64'>)|
| 1783 |510.910`μs`|504.605`μs` `-1.23%`|499.914`μs` `-2.15%`|bench_ufunc.UFunc.time_ufunc_types('radians')|
| 1784 |897.993`μs`|891.008`μs` `-0.78%`|878.675`μs` `-2.15%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 1, 'd')|
| 1785 |343.185`μs`|338.446`μs` `-1.38%`|335.825`μs` `-2.14%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint64'>, 95])|
| 1786 |141.005`μs`|141.176`μs` `0.12%`|137.982`μs` `-2.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 1, 'f')|
| 1787 |3.615`ms`|3.567`ms` `-1.34%`|3.538`ms` `-2.14%`|bench_function_base.Histogram1D.time_full_coverage|
| 1788 |459.363`μs`|459.838`μs` `0.10%`|449.546`μs` `-2.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 4, 'f')|
| 1789 |143.069`μs`|141.085`μs` `-1.39%`|140.015`μs` `-2.13%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 1, 'f')|
| 1790 |59.551`μs`|58.738`μs` `-1.37%`|58.285`μs` `-2.13%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 4, 'f')|
| 1791 |4.909`ms`|4.845`ms` `-1.30%`|4.805`ms` `-2.12%`|bench_lib.Nan.time_nanmedian(200000, 50.0)|
| 1792 |1.104`ms`|1.094`ms` `-0.92%`|1.080`ms` `-2.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 1, 'f')|
| 1793 |146.025`μs`|149.158`μs` `2.15%`|142.933`μs` `-2.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 2, 'd')|
| 1794 |30.296`μs`|29.837`μs` `-1.51%`|29.655`μs` `-2.12%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'complex128')|
| 1795 |1.065`μs`|1.052`μs` `-1.17%`|1.043`μs` `-2.10%`|bench_scalar.ScalarMath.time_abs('float32')|
| 1796 |64.161`μs`|63.573`μs` `-0.92%`|62.813`μs` `-2.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 2, 'd')|
| 1797 |77.818`μs`|76.761`μs` `-1.36%`|76.186`μs` `-2.10%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 4, 'f')|
| 1798 |833.724`μs`|833.585`μs` `-0.02%`|816.277`μs` `-2.09%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 1, 'd')|
| 1799 |164.144`μs`|170.225`μs` `3.71%`|160.735`μs` `-2.08%`|bench_core.Temporaries.time_mid|
| 1800 |10.350`μs`|10.423`μs` `0.70%`|10.135`μs` `-2.08%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int16'>, -8)|
| 1801 |1.076`ms`|1.062`ms` `-1.26%`|1.053`ms` `-2.07%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 4, 'f')|
| 1802 |1.248`ms`|1.285`ms` `3.03%`|1.222`ms` `-2.07%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 2, 'd')|
| 1803 |7.296`μs`|7.422`μs` `1.72%`|7.145`μs` `-2.06%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'int32')|
| 1804 |4.448`μs`|4.541`μs` `2.10%`|4.356`μs` `-2.06%`|bench_itemselection.PutMask.time_dense(False, 'complex64')|
| 1805 |535.510`μs`|529.980`μs` `-1.03%`|524.505`μs` `-2.06%`|bench_function_base.Sort.time_argsort('merge', 'int64', ('random',))|
| 1806 |25.108`μs`|24.706`μs` `-1.60%`|24.596`μs` `-2.04%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 1, 'f')|
| 1807 |383.281`ns`|394.425`ns` `2.91%`|375.491`ns` `-2.03%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray(array([5]))|
| 1808 |949.790`μs`|955.282`μs` `0.58%`|930.600`μs` `-2.02%`|bench_ufunc.UFunc.time_ufunc_types('remainder')|
| 1809 |5.552`μs`|5.495`μs` `-1.02%`|5.440`μs` `-2.02%`|bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.])))|
| 1810 |16.627`μs`|16.535`μs` `-0.55%`|16.292`μs` `-2.01%`|bench_indexing.ScalarIndexing.time_index(0)|
| 1811 |58.919`μs`|58.129`μs` `-1.34%`|57.736`μs` `-2.01%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 4, 'f')|
| 1812 |339.540`μs`|337.406`μs` `-0.63%`|332.753`μs` `-2.00%`|bench_io.LoadtxtReadUint64Integers.time_read_uint64(1000)|
| 1813 |18.687`μs`|18.652`μs` `-0.19%`|18.314`μs` `-2.00%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'int64')|
| 1814 |262.219`μs`|259.615`μs` `-0.99%`|256.990`μs` `-1.99%`|bench_ufunc.UFunc.time_ufunc_types('lcm')|
| 1815 |4.119`μs`|4.106`μs` `-0.31%`|4.037`μs` `-1.99%`|bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'bool'>)|
| 1816 |958.155`μs`|1.031`ms` `7.56%`|939.176`μs` `-1.98%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 2, 'f')|
| 1817 |1.212`ms`|1.191`ms` `-1.77%`|1.188`ms` `-1.98%`|bench_lib.Nan.time_nanargmin(200000, 0.1)|
| 1818 |918.786`μs`|913.384`μs` `-0.59%`|900.624`μs` `-1.98%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 4, 'f')|
| 1819 |15.434`μs`|15.214`μs` `-1.43%`|15.129`μs` `-1.97%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('complex128', 10)|
| 1820 |29.888`μs`|29.537`μs` `-1.18%`|29.299`μs` `-1.97%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'longfloat')|
| 1821 |190.586`μs`|196.868`μs` `3.30%`|186.856`μs` `-1.96%`|bench_core.Core.time_array_float64_l1000|
| 1822 |765.800`μs`|757.578`μs` `-1.07%`|750.828`μs` `-1.96%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'int32')|
| 1823 |720.660`μs`|709.607`μs` `-1.53%`|706.607`μs` `-1.95%`|bench_function_base.Sort.time_argsort('heap', 'int16', ('sorted_block', 10))|
| 1824 |2.931`ms`|2.909`ms` `-0.75%`|2.874`ms` `-1.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 4, 'd')|
| 1825 |509.234`μs`|502.868`μs` `-1.25%`|499.391`μs` `-1.93%`|bench_ufunc.UFunc.time_ufunc_types('degrees')|
| 1826 |111.839`μs`|122.615`μs` `9.64%`|109.684`μs` `-1.93%`|bench_ufunc.UFunc.time_ufunc_types('right_shift')|
| 1827 |4.384`μs`|4.412`μs` `0.64%`|4.300`μs` `-1.92%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype([1])|
| 1828 |312.506`μs`|322.253`μs` `3.12%`|306.503`μs` `-1.92%`|bench_ufunc.CustomInplace.time_double_add_temp|
| 1829 |61.538`μs`|61.124`μs` `-0.67%`|60.359`μs` `-1.92%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'numpy.int8'>)|
| 1830 |596.312`μs`|594.450`μs` `-0.31%`|584.927`μs` `-1.91%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 2, 'f')|
| 1831 |416.381`μs`|417.177`μs` `0.19%`|408.446`μs` `-1.91%`|bench_core.CorrConv.time_convolve(50, 10000, 'full')|
| 1832 |28.073`μs`|31.027`μs` `10.52%`|27.539`μs` `-1.90%`|bench_shape_base.Block.time_no_lists(1)|
| 1833 |901.227`μs`|903.842`μs` `0.29%`|884.085`μs` `-1.90%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 4, 'f')|
| 1834 |3.622`ms`|3.619`ms` `-0.10%`|3.554`ms` `-1.90%`|bench_lib.Nan.time_nanquantile(200000, 90.0)|
| 1835 |2.351`ms`|2.336`ms` `-0.63%`|2.306`ms` `-1.90%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 4, 'f')|
| 1836 |63.888`μs`|64.155`μs` `0.42%`|62.677`μs` `-1.89%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 4, 'f')|
| 1837 |234.818`μs`|272.313`μs` `15.97%`|230.374`μs` `-1.89%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 4, 'd')|
| 1838 |21.392`μs`|21.224`μs` `-0.79%`|20.988`μs` `-1.89%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'complex128')|
| 1839 |705.713`μs`|697.173`μs` `-1.21%`|692.440`μs` `-1.88%`|bench_ufunc.UFunc.time_ufunc_types('negative')|
| 1840 |161.389`μs`|159.194`μs` `-1.36%`|158.362`μs` `-1.88%`|bench_lib.Nan.time_nanvar(200, 50.0)|
| 1841 |144.989`μs`|144.255`μs` `-0.51%`|142.271`μs` `-1.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 1, 'f')|
| 1842 |1.594`ms`|1.595`ms` `0.02%`|1.565`ms` `-1.87%`|bench_lib.Nan.time_nanargmax(200000, 90.0)|
| 1843 |47.244`μs`|46.781`μs` `-0.98%`|46.361`μs` `-1.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 2, 'f')|
| 1844 |9.692`μs`|10.390`μs` `7.21%`|9.511`μs` `-1.87%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'int64')|
| 1845 |2.729`ms`|2.748`ms` `0.70%`|2.678`ms` `-1.86%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 2, 'd')|
| 1846 |13.427`μs`|13.447`μs` `0.15%`|13.180`μs` `-1.84%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'float64')|
| 1847 |75.535`ms`|74.993`ms` `-0.72%`|74.144`ms` `-1.84%`|bench_function_base.Sort.time_sort_worst|
| 1848 |78.733`μs`|77.539`μs` `-1.52%`|77.293`μs` `-1.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 4, 'f')|
| 1849 |75.150`μs`|75.153`μs` `0.00%`|73.781`μs` `-1.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 2, 'd')|
| 1850 |42.042`μs`|41.901`μs` `-0.34%`|41.278`μs` `-1.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 2, 'f')|
| 1851 |11.271`μs`|11.881`μs` `5.41%`|11.067`μs` `-1.82%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'int16')|
| 1852 |437.858`μs`|434.275`μs` `-0.82%`|429.921`μs` `-1.81%`|bench_core.CorrConv.time_correlate(50, 10000, 'valid')|
| 1853 |122.962`μs`|126.496`μs` `2.87%`|120.734`μs` `-1.81%`|bench_linalg.Linalg.time_op('norm', 'longfloat')|
| 1854 |144.033`μs`|144.036`μs` `0.00%`|141.425`μs` `-1.81%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 1, 'f')|
| 1855 |7.362`μs`|7.635`μs` `3.71%`|7.229`μs` `-1.81%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'float16')|
| 1856 |1.759`ms`|1.748`ms` `-0.64%`|1.727`ms` `-1.80%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 2, 'f')|
| 1857 |118.607`ms`|117.899`ms` `-0.60%`|116.471`ms` `-1.80%`|bench_import.Import.time_linalg|
| 1858 |49.919`μs`|49.720`μs` `-0.40%`|49.022`μs` `-1.80%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 2, 'd')|
| 1859 |5.815`μs`|5.846`μs` `0.53%`|5.711`μs` `-1.80%`|bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'object'>)|
| 1860 |52.751`μs`|61.865`μs` `17.28%`|51.804`μs` `-1.79%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 2, 'f')|
| 1861 |12.385`ms`|12.302`ms` `-0.67%`|12.163`ms` `-1.79%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('bool'), 3000)|
| 1862 |61.429`μs`|61.392`μs` `-0.06%`|60.330`μs` `-1.79%`|bench_indexing.ScalarIndexing.time_assign_cast(2)|
| 1863 |1.498`ms`|1.552`ms` `3.62%`|1.472`ms` `-1.78%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 2, 'd')|
| 1864 |189.153`μs`|191.747`μs` `1.37%`|185.793`μs` `-1.78%`|bench_shape_base.Block2D.time_block2d((128, 128), 'uint16', (4, 4))|
| 1865 |1.009`ms`|1.002`ms` `-0.73%`|991.009`μs` `-1.77%`|bench_indexing.Indexing.time_op('indexes_', ':,I', '')|
| 1866 |584.353`μs`|575.866`μs` `-1.45%`|574.005`μs` `-1.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 1, 'f')|
| 1867 |473.757`μs`|478.959`μs` `1.10%`|465.413`μs` `-1.76%`|bench_function_base.Sort.time_argsort('quick', 'int16', ('random',))|
| 1868 |77.911`μs`|77.443`μs` `-0.60%`|76.541`μs` `-1.76%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 4, 'f')|
| 1869 |86.041`μs`|85.158`μs` `-1.03%`|84.529`μs` `-1.76%`|bench_lib.Nan.time_nanmedian(200, 0)|
| 1870 |14.893`μs`|14.755`μs` `-0.92%`|14.634`μs` `-1.74%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint32'>, 43)|
| 1871 |58.194`μs`|58.855`μs` `1.13%`|57.184`μs` `-1.74%`|bench_function_base.Sort.time_argsort('quick', 'int16', ('ordered',))|
| 1872 |5.658`μs`|5.721`μs` `1.10%`|5.560`μs` `-1.73%`|bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), 0, None))|
| 1873 |180.835`ms`|180.860`ms` `0.01%`|177.704`ms` `-1.73%`|bench_shape_base.Block.time_3d(100, 'copy')|
| 1874 |12.905`μs`|12.818`μs` `-0.68%`|12.683`μs` `-1.72%`|bench_ufunc.CustomScalar.time_divide_scalar2(<class 'numpy.float32'>)|
| 1875 |38.382`μs`|37.770`μs` `-1.59%`|37.720`μs` `-1.72%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 1, 'd')|
| 1876 |47.084`μs`|46.694`μs` `-0.83%`|46.273`μs` `-1.72%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 1, 'f')|
| 1877 |66.554`μs`|66.663`μs` `0.16%`|65.410`μs` `-1.72%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 4, 'f')|
| 1878 |5.500`ms`|5.461`ms` `-0.70%`|5.405`ms` `-1.72%`|bench_lib.Nan.time_nanquantile(200000, 50.0)|
| 1879 |30.428`μs`|30.677`μs` `0.82%`|29.907`μs` `-1.71%`|bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'str'>)|
| 1880 |3.236`μs`|3.448`μs` `6.56%`|3.181`μs` `-1.71%`|bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs([1])|
| 1881 |2.020`ms`|2.014`ms` `-0.32%`|1.986`ms` `-1.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 4, 'd')|
| 1882 |136.719`μs`|135.501`μs` `-0.89%`|134.389`μs` `-1.70%`|bench_shape_base.Block2D.time_block2d((32, 32), 'uint32', (4, 4))|
| 1883 |109.830`μs`|108.692`μs` `-1.04%`|107.960`μs` `-1.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 4, 'd')|
| 1884 |46.788`μs`|53.773`μs` `14.93%`|45.994`μs` `-1.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 2, 'f')|
| 1885 |472.592`μs`|465.088`μs` `-1.59%`|464.613`μs` `-1.69%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 2, 'f')|
| 1886 |634.043`μs`|628.256`μs` `-0.91%`|623.350`μs` `-1.69%`|bench_core.Core.time_array_l_view|
| 1887 |2.529`ms`|2.499`ms` `-1.18%`|2.487`ms` `-1.69%`|bench_lib.Nan.time_nanmean(200000, 50.0)|
| 1888 |1.707`μs`|1.704`μs` `-0.20%`|1.679`μs` `-1.68%`|bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'numpy.int32'>)|
| 1889 |39.293`μs`|39.497`μs` `0.52%`|38.633`μs` `-1.68%`|bench_function_base.Sort.time_sort('merge', 'int64', ('sorted_block', 1000))|
| 1890 |475.310`μs`|478.095`μs` `0.59%`|467.396`μs` `-1.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 2, 'f')|
| 1891 |1.677`ms`|1.661`ms` `-0.94%`|1.649`ms` `-1.66%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 1, 'd')|
| 1892 |20.904`μs`|21.870`μs` `4.62%`|20.560`μs` `-1.65%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'longfloat')|
| 1893 |16.755`ms`|16.724`ms` `-0.19%`|16.479`ms` `-1.65%`|bench_linalg.Einsum.time_einsum_outer(<class 'numpy.float64'>)|
| 1894 |27.091`μs`|27.071`μs` `-0.07%`|26.647`μs` `-1.64%`|bench_indexing.ScalarIndexing.time_index(1)|
| 1895 |2.169`ms`|2.137`ms` `-1.48%`|2.133`ms` `-1.64%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 1, 'f')|
| 1896 |1.732`ms`|1.725`ms` `-0.40%`|1.704`ms` `-1.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 2, 'f')|
| 1897 |913.268`μs`|913.842`μs` `0.06%`|898.425`μs` `-1.63%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 1, 'f')|
| 1898 |12.692`μs`|12.898`μs` `1.62%`|12.487`μs` `-1.62%`|bench_ufunc.CustomScalar.time_less_than_scalar2(<class 'numpy.float64'>)|
| 1899 |14.445`μs`|18.507`μs` `28.12%`|14.212`μs` `-1.62%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int32'>, -43)|
| 1900 |20.337`μs`|20.629`μs` `1.44%`|20.008`μs` `-1.62%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'numpy.int16'>)|
| 1901 |369.392`μs`|372.090`μs` `0.73%`|363.437`μs` `-1.61%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 2, 'f')|
| 1902 |3.569`μs`|3.521`μs` `-1.35%`|3.511`μs` `-1.61%`|bench_itemselection.PutMask.time_sparse(True, 'float32')|
| 1903 |53.598`μs`|56.511`μs` `5.43%`|52.737`μs` `-1.61%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 2, 'f')|
| 1904 |905.559`μs`|892.217`μs` `-1.47%`|891.008`μs` `-1.61%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 2, 'f')|
| 1905 |142.183`μs`|142.553`μs` `0.26%`|139.901`μs` `-1.60%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 1, 'f')|
| 1906 |35.324`μs`|35.231`μs` `-0.26%`|34.758`μs` `-1.60%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 1, 'f')|
| 1907 |9.775`μs`|9.901`μs` `1.29%`|9.618`μs` `-1.60%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'complex64')|
| 1908 |14.961`μs`|14.952`μs` `-0.06%`|14.722`μs` `-1.59%`|bench_function_base.Sort.time_argsort('merge', 'int64', ('uniform',))|
| 1909 |8.805`ms`|8.679`ms` `-1.44%`|8.665`ms` `-1.59%`|bench_linalg.Einsum.time_einsum_outer(<class 'numpy.float32'>)|
| 1910 |1.883`ms`|1.869`ms` `-0.73%`|1.853`ms` `-1.59%`|bench_io.Copy.time_memcpy_large_out_of_place('int16')|
| 1911 |910.017`μs`|915.175`μs` `0.57%`|895.592`μs` `-1.59%`|bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint8'>, 95])|
| 1912 |456.925`μs`|454.344`μs` `-0.56%`|449.724`μs` `-1.58%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 4, 'f')|
| 1913 |44.249`μs`|44.411`μs` `0.37%`|43.552`μs` `-1.58%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'numpy.int8'>)|
| 1914 |740.514`μs`|745.436`μs` `0.66%`|728.971`μs` `-1.56%`|bench_random.RNG.time_raw('SFC64')|
| 1915 |10.016`μs`|10.320`μs` `3.04%`|9.860`μs` `-1.56%`|bench_core.CorrConv.time_convolve(50, 10, 'full')|
| 1916 |122.941`μs`|124.669`μs` `1.41%`|121.027`μs` `-1.56%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 4, 'd')|
| 1917 |338.448`μs`|339.403`μs` `0.28%`|333.261`μs` `-1.53%`|bench_function_base.Sort.time_sort('quick', 'int16', ('sorted_block', 10))|
| 1918 |20.735`μs`|20.524`μs` `-1.02%`|20.417`μs` `-1.53%`|bench_ufunc.CustomScalar.time_divide_scalar2(<class 'numpy.float64'>)|
| 1919 |38.108`μs`|38.448`μs` `0.89%`|37.527`μs` `-1.52%`|bench_function_base.Sort.time_sort('merge', 'int16', ('reversed',))|
| 1920 |74.602`μs`|73.809`μs` `-1.06%`|73.468`μs` `-1.52%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 2, 'd')|
| 1921 |9.373`μs`|9.271`μs` `-1.09%`|9.231`μs` `-1.52%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int8'>, -8)|
| 1922 |21.332`μs`|21.168`μs` `-0.77%`|21.009`μs` `-1.52%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 1, 'f')|
| 1923 |59.409`μs`|60.010`μs` `1.01%`|58.511`μs` `-1.51%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 4, 'f')|
| 1924 |13.736`μs`|15.578`μs` `13.41%`|13.529`μs` `-1.51%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'float64')|
| 1925 |1.055`ms`|1.052`ms` `-0.21%`|1.039`ms` `-1.51%`|bench_indexing.Indexing.time_op('indexes_rand_', ':,I', '')|
| 1926 |35.979`μs`|36.588`μs` `1.69%`|35.438`μs` `-1.50%`|bench_lib.Nan.time_nanprod(200, 2.0)|
| 1927 |14.097`μs`|14.103`μs` `0.04%`|13.885`μs` `-1.50%`|bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'float32')|
| 1928 |63.107`ms`|64.444`ms` `2.12%`|62.160`ms` `-1.50%`|bench_ma.Concatenate.time_it('masked', 2000)|
| 1929 |11.203`ms`|11.159`ms` `-0.39%`|11.035`ms` `-1.50%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'float16')|
| 1930 |14.854`ms`|15.365`ms` `3.44%`|14.634`ms` `-1.49%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int64', 100000)|
| 1931 |56.443`μs`|55.773`μs` `-1.19%`|55.605`μs` `-1.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 2, 'f')|
| 1932 |1.063`ms`|1.121`ms` `5.43%`|1.048`ms` `-1.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 2, 'd')|
| 1933 |47.849`μs`|47.382`μs` `-0.98%`|47.140`μs` `-1.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 2, 'f')|
| 1934 |878.701`μs`|879.008`μs` `0.04%`|865.854`μs` `-1.46%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 1, 'd')|
| 1935 |9.811`μs`|9.716`μs` `-0.97%`|9.668`μs` `-1.46%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'float64')|
| 1936 |7.247`μs`|7.395`μs` `2.05%`|7.141`μs` `-1.46%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'int16')|
| 1937 |440.475`μs`|440.504`μs` `0.01%`|434.150`μs` `-1.44%`|bench_function_base.Sort.time_argsort('quick', 'int64', ('sorted_block', 10))|
| 1938 |1.734`ms`|1.724`ms` `-0.55%`|1.709`ms` `-1.43%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 1, 'f')|
| 1939 |4.425`s`|4.406`s` `-0.42%`|4.361`s` `-1.43%`|bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('int64'), 300000)|
| 1940 |3.397`μs`|3.380`μs` `-0.49%`|3.348`μs` `-1.42%`|bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'numpy.int8'>)|
| 1941 |33.988`μs`|34.156`μs` `0.49%`|33.505`μs` `-1.42%`|bench_core.Core.time_array_l100|
| 1942 |901.753`ns`|894.794`ns` `-0.77%`|888.954`ns` `-1.42%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray(5)|
| 1943 |14.225`μs`|14.437`μs` `1.49%`|14.023`μs` `-1.42%`|bench_scalar.ScalarMath.time_addition_pyint('float16')|
| 1944 |21.661`μs`|21.785`μs` `0.57%`|21.354`μs` `-1.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 1, 'f')|
| 1945 |1.587`ms`|1.570`ms` `-1.12%`|1.565`ms` `-1.41%`|bench_indexing.Indexing.time_op('indexes_', 'np.ix_(I, I)', '=1')|
| 1946 |1.114`ms`|1.102`ms` `-1.05%`|1.098`ms` `-1.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 2, 'f')|
| 1947 |1.808`ms`|1.800`ms` `-0.45%`|1.782`ms` `-1.40%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 4, 'f')|
| 1948 |869.785`μs`|862.354`μs` `-0.85%`|857.662`μs` `-1.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 2, 'f')|
| 1949 |1.031`s`|1.035`s` `0.31%`|1.017`s` `-1.39%`|bench_core.CorrConv.time_convolve(100000, 10000, 'same')|
| 1950 |1.006`ms`|1.005`ms` `-0.02%`|991.691`μs` `-1.38%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 1, 'd')|
| 1951 |89.223`μs`|90.724`μs` `1.68%`|87.997`μs` `-1.37%`|bench_core.Core.time_diag_l100|
| 1952 |1.997`ms`|2.035`ms` `1.89%`|1.969`ms` `-1.37%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 1, 'f')|
| 1953 |30.909`μs`|30.615`μs` `-0.95%`|30.485`μs` `-1.37%`|bench_lib.Nan.time_nancumsum(200, 2.0)|
| 1954 |255.795`μs`|264.563`μs` `3.43%`|252.286`μs` `-1.37%`|bench_function_base.Sort.time_sort('quick', 'int16', ('sorted_block', 1000))|
| 1955 |50.812`μs`|52.802`μs` `3.92%`|50.117`μs` `-1.37%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'complex256')|
| 1956 |1.274`ms`|1.315`ms` `3.23%`|1.256`ms` `-1.36%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 4, 'd')|
| 1957 |28.210`ms`|28.102`ms` `-0.38%`|27.825`ms` `-1.36%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float32', 100000)|
| 1958 |1.141`ms`|1.211`ms` `6.17%`|1.125`ms` `-1.36%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 4, 'd')|
| 1959 |143.112`μs`|141.258`μs` `-1.30%`|141.183`μs` `-1.35%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 2, 'f')|
| 1960 |3.787`ms`|3.787`ms` `-0.00%`|3.736`ms` `-1.34%`|bench_function_base.Histogram1D.time_fine_binning|
| 1961 |2.508`μs`|2.544`μs` `1.45%`|2.475`μs` `-1.32%`|bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype(1)|
| 1962 |1.022`ms`|1.021`ms` `-0.10%`|1.009`ms` `-1.32%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 1, 'f')|
| 1963 |1.263`ms`|1.257`ms` `-0.50%`|1.246`ms` `-1.32%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 4, 'd')|
| 1964 |34.580`μs`|36.054`μs` `4.26%`|34.124`μs` `-1.32%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int64'>, -8)|
| 1965 |114.954`μs`|113.873`μs` `-0.94%`|113.441`μs` `-1.32%`|bench_ufunc.UFunc.time_ufunc_types('left_shift')|
| 1966 |78.138`μs`|78.894`μs` `0.97%`|77.110`μs` `-1.32%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 2, 'd')|
| 1967 |1.087`ms`|1.080`ms` `-0.65%`|1.072`ms` `-1.31%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 1, 'f')|
| 1968 |10.001`ms`|9.948`ms` `-0.53%`|9.870`ms` `-1.31%`|bench_linalg.Eindot.time_einsum_ij_jk_a_b|
| 1969 |3.719`μs`|3.733`μs` `0.38%`|3.670`μs` `-1.31%`|bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'object'>)|
| 1970 |11.331`μs`|11.873`μs` `4.78%`|11.183`μs` `-1.31%`|bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'str'>)|
| 1971 |1.435`ms`|1.449`ms` `0.99%`|1.417`ms` `-1.30%`|bench_lib.Nan.time_nanmean(200000, 0)|
| 1972 |1.208`ms`|1.212`ms` `0.35%`|1.192`ms` `-1.30%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 2, 'd')|
| 1973 |728.161`μs`|730.774`μs` `0.36%`|718.757`μs` `-1.29%`|bench_function_base.Sort.time_argsort('heap', 'float64', ('sorted_block', 1000))|
| 1974 |21.376`μs`|22.737`μs` `6.37%`|21.100`μs` `-1.29%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'longfloat')|
| 1975 |43.218`μs`|44.178`μs` `2.22%`|42.660`μs` `-1.29%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 4, 'D')|
| 1976 |283.839`μs`|289.895`μs` `2.13%`|280.178`μs` `-1.29%`|bench_shape_base.Block2D.time_block2d((128, 128), 'uint64', (4, 4))|
| 1977 |89.787`μs`|90.688`μs` `1.00%`|88.631`μs` `-1.29%`|bench_function_base.Median.time_even_inplace|
| 1978 |198.811`μs`|200.153`μs` `0.67%`|196.252`μs` `-1.29%`|bench_io.LoadtxtReadUint64Integers.time_read_uint64_neg_values(550)|
| 1979 |780.045`μs`|774.757`μs` `-0.68%`|770.041`μs` `-1.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 2, 'd')|
| 1980 |2.355`ms`|2.345`ms` `-0.42%`|2.325`ms` `-1.27%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 2, 'd')|
| 1981 |4.009`μs`|4.157`μs` `3.70%`|3.958`μs` `-1.27%`|bench_itemselection.PutMask.time_dense(False, 'float16')|
| 1982 |135.819`μs`|135.201`μs` `-0.45%`|134.099`μs` `-1.27%`|bench_shape_base.Block2D.time_block2d((64, 64), 'uint8', (4, 4))|
| 1983 |59.125`μs`|59.636`μs` `0.87%`|58.378`μs` `-1.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 4, 'f')|
| 1984 |1.766`ms`|1.755`ms` `-0.64%`|1.744`ms` `-1.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 1, 'f')|
| 1985 |924.439`ns`|916.620`ns` `-0.85%`|912.962`ns` `-1.24%`|bench_scalar.ScalarMath.time_multiplication('complex128')|
| 1986 |1.073`ms`|1.134`ms` `5.69%`|1.060`ms` `-1.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 1, 'd')|
| 1987 |778.458`μs`|769.686`μs` `-1.13%`|768.829`μs` `-1.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 1, 'd')|
| 1988 |114.008`μs`|113.520`μs` `-0.43%`|112.600`μs` `-1.24%`|bench_function_base.Median.time_even|
| 1989 |46.932`μs`|47.350`μs` `0.89%`|46.352`μs` `-1.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 1, 'f')|
| 1990 |1.344`ms`|1.332`ms` `-0.91%`|1.327`ms` `-1.23%`|bench_core.PackBits.time_packbits_axis0(<class 'numpy.uint64'>)|
| 1991 |1.231`ms`|1.226`ms` `-0.44%`|1.216`ms` `-1.23%`|bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint16', (4, 4))|
| 1992 |52.353`μs`|51.998`μs` `-0.68%`|51.710`μs` `-1.23%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 1, 'd')|
| 1993 |92.322`μs`|95.975`μs` `3.96%`|91.191`μs` `-1.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 2, 'f')|
| 1994 |57.160`μs`|56.856`μs` `-0.53%`|56.461`μs` `-1.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 1, 'd')|
| 1995 |1.140`ms`|1.218`ms` `6.82%`|1.126`ms` `-1.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 4, 'd')|
| 1996 |188.540`μs`|190.183`μs` `0.87%`|186.238`μs` `-1.22%`|bench_core.VarComplex.time_var(10000)|
| 1997 |152.881`μs`|164.182`μs` `7.39%`|151.014`μs` `-1.22%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 2, 'd')|
| 1998 |2.253`μs`|2.243`μs` `-0.45%`|2.226`μs` `-1.22%`|bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg(1)|
| 1999 |115.780`μs`|115.150`μs` `-0.54%`|114.372`μs` `-1.22%`|bench_core.UnpackBits.time_unpackbits_axis1|
| 2000 |2.286`ms`|2.410`ms` `5.43%`|2.258`ms` `-1.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 2, 'f')|
| 2001 |468.831`μs`|468.330`μs` `-0.11%`|463.150`μs` `-1.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 1, 'd')|
| 2002 |34.956`μs`|34.892`μs` `-0.18%`|34.534`μs` `-1.21%`|bench_function_base.Sort.time_argsort('heap', 'int64', ('uniform',))|
| 2003 |3.264`ms`|3.245`ms` `-0.60%`|3.225`ms` `-1.21%`|bench_io.LoadtxtReadUint64Integers.time_read_uint64(10000)|
| 2004 |142.540`μs`|143.748`μs` `0.85%`|140.821`μs` `-1.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 2, 'f')|
| 2005 |23.364`μs`|23.599`μs` `1.01%`|23.083`μs` `-1.20%`|bench_core.Core.time_hstack_l|
| 2006 |156.400`μs`|165.600`μs` `5.88%`|154.518`μs` `-1.20%`|bench_linalg.Einsum.time_einsum_multiply(<class 'numpy.float64'>)|
| 2007 |61.581`μs`|65.710`μs` `6.71%`|60.842`μs` `-1.20%`|bench_function_base.Sort.time_sort('quick', 'int16', ('uniform',))|
| 2008 |1.223`ms`|1.217`ms` `-0.49%`|1.208`ms` `-1.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 2, 'f')|
| 2009 |983.852`μs`|985.884`μs` `0.21%`|972.217`μs` `-1.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 4, 'd')|
| 2010 |142.603`μs`|142.790`μs` `0.13%`|140.917`μs` `-1.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 1, 'd')|
| 2011 |610.335`μs`|607.770`μs` `-0.42%`|603.131`μs` `-1.18%`|bench_ma.UFunc.time_2d(False, True, 1000)|
| 2012 |458.617`μs`|473.831`μs` `3.32%`|453.213`μs` `-1.18%`|bench_function_base.Sort.time_sort('heap', 'float64', ('ordered',))|
| 2013 |917.843`μs`|930.925`μs` `1.43%`|907.050`μs` `-1.18%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 2, 'd')|
| 2014 |17.939`μs`|17.829`μs` `-0.61%`|17.729`μs` `-1.17%`|bench_function_base.Sort.time_argsort('merge', 'int64', ('reversed',))|
| 2015 |613.343`μs`|607.329`μs` `-0.98%`|606.153`μs` `-1.17%`|bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'object'>)|
| 2016 |81.938`μs`|81.891`μs` `-0.06%`|80.982`μs` `-1.17%`|bench_shape_base.Block2D.time_block2d((128, 128), 'uint8', (2, 2))|
| 2017 |9.226`ms`|13.339`ms` `44.58%`|9.118`ms` `-1.17%`|bench_linalg.Linalg.time_op('pinv', 'complex128')|
| 2018 |1.042`ms`|1.043`ms` `0.04%`|1.030`ms` `-1.16%`|bench_ufunc.UFunc.time_ufunc_types('absolute')|
| 2019 |9.600`μs`|9.711`μs` `1.16%`|9.489`μs` `-1.16%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'complex64')|
| 2020 |20.389`μs`|20.646`μs` `1.26%`|20.154`μs` `-1.15%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'numpy.int32'>)|
| 2021 |1.669`μs`|1.691`μs` `1.27%`|1.650`μs` `-1.15%`|bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'numpy.int16'>)|
| 2022 |1.856`ms`|1.860`ms` `0.20%`|1.835`ms` `-1.15%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 1, 'd')|
| 2023 |18.327`μs`|18.526`μs` `1.09%`|18.116`μs` `-1.15%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'numpy.int8'>)|
| 2024 |1.016`μs`|1.013`μs` `-0.29%`|1.005`μs` `-1.14%`|bench_scalar.ScalarMath.time_addition('longfloat')|
| 2025 |1.528`ms`|1.520`ms` `-0.52%`|1.511`ms` `-1.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 4, 'd')|
| 2026 |1.044`ms`|1.090`ms` `4.42%`|1.032`ms` `-1.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 1, 'd')|
| 2027 |4.373`μs`|4.376`μs` `0.06%`|4.323`μs` `-1.14%`|bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype([1])|
| 2028 |2.344`ms`|2.324`ms` `-0.86%`|2.318`ms` `-1.13%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 2, 'd')|
| 2029 |2.280`ms`|2.274`ms` `-0.27%`|2.254`ms` `-1.13%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 2, 'f')|
| 2030 |1.028`μs`|1.018`μs` `-0.98%`|1.017`μs` `-1.12%`|bench_scalar.ScalarMath.time_multiplication('complex256')|
| 2031 |1.046`ms`|1.097`ms` `4.87%`|1.034`ms` `-1.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 1, 'd')|
| 2032 |63.363`μs`|65.259`μs` `2.99%`|62.654`μs` `-1.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 2, 'd')|
| 2033 |2.158`ms`|2.158`ms` `0.00%`|2.134`ms` `-1.11%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 4, 'd')|
| 2034 |5.597`μs`|5.645`μs` `0.86%`|5.535`μs` `-1.11%`|bench_itemselection.PutMask.time_dense(True, 'complex256')|
| 2035 |166.219`μs`|172.332`μs` `3.68%`|164.405`μs` `-1.09%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 1, 'd')|
| 2036 |14.800`μs`|14.688`μs` `-0.76%`|14.639`μs` `-1.09%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint32'>, 8)|
| 2037 |2.682`ms`|2.682`ms` `-0.01%`|2.653`ms` `-1.09%`|bench_lib.Nan.time_nancumsum(200000, 50.0)|
| 2038 |72.947`μs`|73.299`μs` `0.48%`|72.156`μs` `-1.09%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'numpy.int64'>)|
| 2039 |66.649`μs`|67.620`μs` `1.46%`|65.926`μs` `-1.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 2, 'd')|
| 2040 |3.881`ms`|3.943`ms` `1.60%`|3.839`ms` `-1.08%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'object'>)|
| 2041 |105.136`ms`|104.704`ms` `-0.41%`|104.001`ms` `-1.08%`|bench_io.LoadtxtCSVSkipRows.time_skiprows_csv(0)|
| 2042 |38.759`μs`|38.488`μs` `-0.70%`|38.341`μs` `-1.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 2, 'f')|
| 2043 |19.842`μs`|19.669`μs` `-0.87%`|19.628`μs` `-1.08%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'numpy.int64'>)|
| 2044 |65.484`μs`|65.159`μs` `-0.50%`|64.780`μs` `-1.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 4, 'f')|
| 2045 |18.189`μs`|18.071`μs` `-0.65%`|17.994`μs` `-1.07%`|bench_io.Copy.time_strided_copy('complex64')|
| 2046 |67.461`μs`|66.841`μs` `-0.92%`|66.737`μs` `-1.07%`|bench_function_base.Sort.time_argsort('quick', 'int64', ('ordered',))|
| 2047 |73.210`μs`|80.348`μs` `9.75%`|72.432`μs` `-1.06%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'numpy.int8'>)|
| 2048 |15.040`μs`|15.179`μs` `0.93%`|14.881`μs` `-1.06%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'bool'>)|
| 2049 |1.080`μs`|1.096`μs` `1.46%`|1.069`μs` `-1.05%`|bench_scalar.ScalarMath.time_abs('complex256')|
| 2050 |85.318`μs`|85.416`μs` `0.11%`|84.420`μs` `-1.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 1, 'd')|
| 2051 |65.189`μs`|65.352`μs` `0.25%`|64.504`μs` `-1.05%`|bench_function_base.Sort.time_sort('quick', 'int64', ('uniform',))|
| 2052 |41.835`μs`|42.180`μs` `0.82%`|41.395`μs` `-1.05%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 2, 'f')|
| 2053 |14.530`μs`|18.217`μs` `25.37%`|14.378`μs` `-1.04%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int32'>, 43)|
| 2054 |507.259`μs`|514.323`μs` `1.39%`|501.982`μs` `-1.04%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 4, 'f')|
| 2055 |3.777`μs`|3.766`μs` `-0.28%`|3.738`μs` `-1.03%`|bench_io.Copy.time_cont_assign('float32')|
| 2056 |62.380`μs`|62.269`μs` `-0.18%`|61.743`μs` `-1.02%`|bench_ma.UFunc.time_2d(True, False, 10)|
| 2057 |2.454`ms`|3.429`ms` `39.74%`|2.429`ms` `-1.02%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 2, 'd')|
| 2058 |52.115`μs`|52.328`μs` `0.41%`|51.585`μs` `-1.02%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 2, 'f')|
| 2059 |77.506`μs`|76.968`μs` `-0.69%`|76.718`μs` `-1.02%`|bench_core.VarComplex.time_var(100)|
| 2060 |15.556`μs`|25.167`μs` `61.78%`|15.399`μs` `-1.01%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 4, 'F')|
| 2061 |159.821`μs`|163.352`μs` `2.21%`|158.209`μs` `-1.01%`|bench_lib.Nan.time_nanvar(200, 2.0)|
| 2062 |1.456`ms`|1.458`ms` `0.08%`|1.442`ms` `-1.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 1, 'd')|
| 2063 |65.885`μs`|65.833`μs` `-0.08%`|65.225`μs` `-1.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 4, 'f')|
| 2064 |10.283`μs`|10.396`μs` `1.10%`|10.181`μs` `-0.99%`|bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'int32')|
| 2065 |14.351`ms`|14.247`ms` `-0.73%`|14.208`ms` `-0.99%`|bench_lib.Unique.time_unique(200000, 0)|
| 2066 |340.486`μs`|339.664`μs` `-0.24%`|337.103`μs` `-0.99%`|bench_function_base.Sort.time_sort('quick', 'int64', ('sorted_block', 100))|
| 2067 |12.556`μs`|12.663`μs` `0.85%`|12.431`μs` `-0.99%`|bench_core.CorrConv.time_convolve(1000, 10, 'valid')|
| 2068 |1.145`μs`|1.192`μs` `4.05%`|1.134`μs` `-0.99%`|bench_core.Core.time_zeros_100|
| 2069 |898.469`μs`|926.050`μs` `3.07%`|889.633`μs` `-0.98%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 1, 'd')|
| 2070 |34.311`μs`|44.348`μs` `29.25%`|33.974`μs` `-0.98%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int64'>, 8)|
| 2071 |81.121`μs`|80.671`μs` `-0.55%`|80.328`μs` `-0.98%`|bench_shape_base.Block2D.time_block2d((64, 64), 'uint32', (2, 2))|
| 2072 |2.753`μs`|2.763`μs` `0.36%`|2.727`μs` `-0.98%`|bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray([1])|
| 2073 |45.738`μs`|45.296`μs` `-0.97%`|45.292`μs` `-0.97%`|bench_core.CorrConv.time_correlate(50, 1000, 'valid')|
| 2074 |2.081`ms`|2.064`ms` `-0.79%`|2.061`ms` `-0.97%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 4, 'f')|
| 2075 |51.059`μs`|50.866`μs` `-0.38%`|50.566`μs` `-0.97%`|bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'complex256')|
| 2076 |1.156`ms`|1.146`ms` `-0.94%`|1.145`ms` `-0.96%`|bench_lib.Nan.time_nanargmax(200000, 0.1)|
| 2077 |937.555`μs`|931.086`μs` `-0.69%`|928.547`μs` `-0.96%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 4, 'd')|
| 2078 |18.379`μs`|18.742`μs` `1.98%`|18.206`μs` `-0.94%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'numpy.int64'>)|
| 2079 |1.165`ms`|1.194`ms` `2.47%`|1.154`ms` `-0.94%`|bench_lib.Nan.time_nansum(200000, 2.0)|
| 2080 |51.719`μs`|51.531`μs` `-0.36%`|51.235`μs` `-0.94%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 2, 'f')|
| 2081 |48.273`μs`|47.965`μs` `-0.64%`|47.822`μs` `-0.93%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 1, 'D')|
| 2082 |1.076`ms`|1.129`ms` `4.89%`|1.066`ms` `-0.92%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 2, 'd')|
| 2083 |1.793`μs`|1.811`μs` `1.02%`|1.776`μs` `-0.92%`|bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'numpy.int64'>)|
| 2084 |49.053`μs`|49.607`μs` `1.13%`|48.605`μs` `-0.91%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'numpy.int8'>)|
| 2085 |65.146`μs`|65.383`μs` `0.36%`|64.552`μs` `-0.91%`|bench_function_base.Sort.time_sort('merge', 'int64', ('sorted_block', 100))|
| 2086 |522.604`μs`|521.355`μs` `-0.24%`|517.855`μs` `-0.91%`|bench_function_base.Sort.time_argsort('quick', 'int64', ('random',))|
| 2087 |126.590`ms`|129.042`ms` `1.94%`|125.440`ms` `-0.91%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'object'>)|
| 2088 |2.257`μs`|2.255`μs` `-0.07%`|2.236`μs` `-0.91%`|bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs(array([5]))|
| 2089 |32.272`μs`|32.806`μs` `1.66%`|31.979`μs` `-0.91%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'object'>)|
| 2090 |12.771`μs`|13.523`μs` `5.89%`|12.657`μs` `-0.90%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 4, 'F')|
| 2091 |3.597`μs`|3.711`μs` `3.17%`|3.565`μs` `-0.89%`|bench_itemselection.PutMask.time_sparse(True, 'int32')|
| 2092 |1.147`ms`|1.175`ms` `2.46%`|1.137`ms` `-0.88%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 1, 'd')|
| 2093 |28.269`ms`|28.586`ms` `1.12%`|28.021`ms` `-0.88%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float64', 100000)|
| 2094 |19.030`μs`|18.951`μs` `-0.42%`|18.864`μs` `-0.87%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 4, 'D')|
| 2095 |107.287`μs`|106.389`μs` `-0.84%`|106.356`μs` `-0.87%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 4, 'd')|
| 2096 |28.669`μs`|29.027`μs` `1.25%`|28.421`μs` `-0.86%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 4, 'D')|
| 2097 |6.864`μs`|6.830`μs` `-0.50%`|6.805`μs` `-0.86%`|bench_core.CorrConv.time_correlate(1000, 10, 'valid')|
| 2098 |3.850`ms`|3.915`ms` `1.69%`|3.817`ms` `-0.86%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'object'>)|
| 2099 |71.316`μs`|72.029`μs` `1.00%`|70.706`μs` `-0.86%`|bench_core.VarComplex.time_var(10)|
| 2100 |21.631`μs`|22.517`μs` `4.10%`|21.446`μs` `-0.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 1, 'f')|
| 2101 |119.778`μs`|119.782`μs` `0.00%`|118.763`μs` `-0.85%`|bench_function_base.Select.time_select|
| 2102 |39.416`μs`|39.638`μs` `0.56%`|39.083`μs` `-0.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 1, 'd')|
| 2103 |2.199`ms`|2.196`ms` `-0.14%`|2.180`ms` `-0.85%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 2, 'f')|
| 2104 |45.659`μs`|45.760`μs` `0.22%`|45.273`μs` `-0.84%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 1, 'f')|
| 2105 |53.924`ms`|53.779`ms` `-0.27%`|53.471`ms` `-0.84%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('object', 100000)|
| 2106 |1.683`μs`|1.703`μs` `1.18%`|1.669`μs` `-0.84%`|bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'numpy.int8'>)|
| 2107 |1.053`ms`|1.070`ms` `1.66%`|1.044`ms` `-0.84%`|bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint16', (2, 2))|
| 2108 |109.212`μs`|109.366`μs` `0.14%`|108.302`μs` `-0.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 4, 'd')|
| 2109 |888.308`μs`|890.717`μs` `0.27%`|880.925`μs` `-0.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 1, 'f')|
| 2110 |35.101`μs`|36.565`μs` `4.17%`|34.810`μs` `-0.83%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 4, 'F')|
| 2111 |92.425`μs`|93.046`μs` `0.67%`|91.661`μs` `-0.83%`|bench_ma.UFunc.time_scalar_1d(True, False, 1000)|
| 2112 |1.111`ms`|1.126`ms` `1.33%`|1.102`ms` `-0.83%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 4, 'f')|
| 2113 |3.993`μs`|4.112`μs` `2.98%`|3.960`μs` `-0.82%`|bench_itemselection.PutMask.time_sparse(False, 'complex64')|
| 2114 |2.425`ms`|2.453`ms` `1.15%`|2.406`ms` `-0.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 4, 'd')|
| 2115 |124.887`μs`|125.643`μs` `0.60%`|123.868`μs` `-0.82%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 4, 'd')|
| 2116 |49.286`μs`|49.496`μs` `0.43%`|48.884`μs` `-0.81%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 2, 'd')|
| 2117 |69.644`μs`|71.084`μs` `2.07%`|69.089`μs` `-0.80%`|bench_shape_base.Block2D.time_block2d((32, 32), 'uint64', (2, 2))|
| 2118 |13.301`μs`|13.344`μs` `0.32%`|13.195`μs` `-0.79%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'complex64')|
| 2119 |2.081`ms`|2.069`ms` `-0.57%`|2.064`ms` `-0.79%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 4, 'd')|
| 2120 |447.663`μs`|445.046`μs` `-0.58%`|444.129`μs` `-0.79%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 2, 'f')|
| 2121 |1.317`ms`|1.405`ms` `6.67%`|1.307`ms` `-0.79%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'object'>)|
| 2122 |1.061`μs`|1.063`μs` `0.20%`|1.053`μs` `-0.78%`|bench_scalar.ScalarMath.time_abs('complex64')|
| 2123 |1.339`ms`|1.346`ms` `0.52%`|1.329`ms` `-0.77%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 4, 'd')|
| 2124 |120.024`μs`|120.573`μs` `0.46%`|119.104`μs` `-0.77%`|bench_shape_base.Block2D.time_block2d((16, 16), 'uint8', (4, 4))|
| 2125 |1.631`ms`|1.629`ms` `-0.10%`|1.619`ms` `-0.76%`|bench_indexing.Indexing.time_op('indexes_', 'np.ix_(I, I)', '')|
| 2126 |29.229`μs`|29.384`μs` `0.53%`|29.006`μs` `-0.76%`|bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'longfloat')|
| 2127 |89.653`μs`|89.216`μs` `-0.49%`|88.976`μs` `-0.75%`|bench_function_base.Sort.time_argsort('merge', 'int16', ('sorted_block', 1000))|
| 2128 |98.182`μs`|102.440`μs` `4.34%`|97.442`μs` `-0.75%`|bench_function_base.Sort.time_argsort('merge', 'int16', ('random',))|
| 2129 |94.067`μs`|95.323`μs` `1.34%`|93.366`μs` `-0.75%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 1, 'f')|
| 2130 |935.601`μs`|946.842`μs` `1.20%`|928.634`μs` `-0.74%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 4, 'f')|
| 2131 |59.571`μs`|59.612`μs` `0.07%`|59.130`μs` `-0.74%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 2, 'f')|
| 2132 |189.056`μs`|188.058`μs` `-0.53%`|187.666`μs` `-0.74%`|bench_ufunc.UFunc.time_ufunc_types('isfinite')|
| 2133 |71.315`μs`|71.742`μs` `0.60%`|70.792`μs` `-0.73%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'numpy.int64'>)|
| 2134 |949.606`ms`|953.428`ms` `0.40%`|942.688`ms` `-0.73%`|bench_core.CorrConv.time_correlate(100000, 10000, 'valid')|
| 2135 |925.976`μs`|923.217`μs` `-0.30%`|919.259`μs` `-0.73%`|bench_random.Random.time_rng('poisson 10')|
| 2136 |85.338`μs`|84.759`μs` `-0.68%`|84.720`μs` `-0.72%`|bench_lib.Nan.time_nanmedian(200, 0.1)|
| 2137 |960.620`μs`|953.717`μs` `-0.72%`|953.676`μs` `-0.72%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 2, 'd')|
| 2138 |19.957`μs`|20.885`μs` `4.65%`|19.815`μs` `-0.71%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'numpy.int16'>)|
| 2139 |35.661`ms`|36.121`ms` `1.29%`|35.406`ms` `-0.71%`|bench_linalg.Eindot.time_tensordot_a_b_axes_1_0_0_1|
| 2140 |945.565`ms`|962.550`ms` `1.80%`|938.843`ms` `-0.71%`|bench_core.CorrConv.time_convolve(100000, 10000, 'valid')|
| 2141 |2.579`ms`|2.642`ms` `2.43%`|2.561`ms` `-0.71%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'object'>)|
| 2142 |1.674`μs`|1.705`μs` `1.84%`|1.662`μs` `-0.71%`|bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'bool'>)|
| 2143 |139.839`μs`|140.928`μs` `0.78%`|138.858`μs` `-0.70%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 1, 'f')|
| 2144 |315.409`μs`|314.548`μs` `-0.27%`|313.245`μs` `-0.69%`|bench_function_base.Sort.time_argsort('quick', 'int64', ('sorted_block', 1000))|
| 2145 |81.854`μs`|81.887`μs` `0.04%`|81.296`μs` `-0.68%`|bench_ma.UFunc.time_1d(True, False, 1000)|
| 2146 |13.276`μs`|13.655`μs` `2.85%`|13.186`μs` `-0.68%`|bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'complex128')|
| 2147 |337.539`μs`|340.321`μs` `0.82%`|335.261`μs` `-0.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 1, 'f')|
| 2148 |1.401`ms`|1.414`ms` `0.91%`|1.391`ms` `-0.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 1, 'd')|
| 2149 |91.609`μs`|92.488`μs` `0.96%`|90.992`μs` `-0.67%`|bench_core.CorrConv.time_convolve(1000, 100, 'valid')|
| 2150 |45.351`μs`|45.451`μs` `0.22%`|45.046`μs` `-0.67%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 1, 'f')|
| 2151 |1.005`ms`|1.006`ms` `0.09%`|998.109`μs` `-0.67%`|bench_shape_base.Block.time_nested(100)|
| 2152 |350.308`ms`|348.610`ms` `-0.48%`|347.971`ms` `-0.67%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('str', 100000)|
| 2153 |46.502`μs`|50.603`μs` `8.82%`|46.203`μs` `-0.64%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 1, 'f')|
| 2154 |6.637`μs`|6.601`μs` `-0.54%`|6.594`μs` `-0.64%`|bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'numpy.int32'>)|
| 2155 |610.528`ms`|638.197`ms` `4.53%`|606.625`ms` `-0.64%`|bench_app.LaplaceInplace.time_it('normal')|
| 2156 |3.732`μs`|3.736`μs` `0.11%`|3.708`μs` `-0.63%`|bench_itemselection.PutMask.time_sparse(True, 'int16')|
| 2157 |5.671`ms`|5.650`ms` `-0.36%`|5.635`ms` `-0.63%`|bench_core.Core.time_eye_3000|
| 2158 |1.079`μs`|1.096`μs` `1.60%`|1.072`μs` `-0.63%`|bench_scalar.ScalarMath.time_abs('float16')|
| 2159 |377.973`ms`|385.481`ms` `1.99%`|375.601`ms` `-0.63%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'object'>)|
| 2160 |1.433`ms`|2.546`ms` `77.61%`|1.424`ms` `-0.62%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 4, 'f')|
| 2161 |105.822`μs`|105.367`μs` `-0.43%`|105.168`μs` `-0.62%`|bench_shape_base.Block.time_nested(1)|
| 2162 |378.607`μs`|382.874`μs` `1.13%`|376.271`μs` `-0.62%`|bench_function_base.Sort.time_sort('heap', 'int16', ('ordered',))|
| 2163 |576.733`μs`|578.474`μs` `0.30%`|573.190`μs` `-0.61%`|bench_ufunc.UFunc.time_ufunc_types('less')|
| 2164 |7.425`μs`|7.445`μs` `0.27%`|7.379`μs` `-0.61%`|bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'int16')|
| 2165 |19.394`μs`|19.323`μs` `-0.37%`|19.276`μs` `-0.61%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'numpy.int32'>)|
| 2166 |40.228`μs`|40.802`μs` `1.43%`|39.984`μs` `-0.61%`|bench_random.Random.time_rng('normal')|
| 2167 |2.615`ms`|2.660`ms` `1.72%`|2.599`ms` `-0.61%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'object'>)|
| 2168 |20.066`μs`|20.063`μs` `-0.02%`|19.946`μs` `-0.60%`|bench_shape_base.Block.time_block_simple_row_wise(1)|
| 2169 |19.297`μs`|19.670`μs` `1.94%`|19.182`μs` `-0.60%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'numpy.int8'>)|
| 2170 |1.038`ms`|1.035`ms` `-0.32%`|1.032`ms` `-0.59%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 2, 'f')|
| 2171 |42.196`μs`|42.212`μs` `0.04%`|41.950`μs` `-0.58%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 2, 'f')|
| 2172 |17.993`μs`|17.924`μs` `-0.38%`|17.888`μs` `-0.58%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('object', 10)|
| 2173 |1.057`s`|1.054`s` `-0.22%`|1.051`s` `-0.58%`|bench_core.CorrConv.time_correlate(100000, 10000, 'full')|
| 2174 |27.406`μs`|27.637`μs` `0.84%`|27.248`μs` `-0.58%`|bench_ufunc.UFunc.time_ufunc_types('invert')|
| 2175 |1.496`ms`|1.509`ms` `0.90%`|1.487`ms` `-0.57%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int64', 10000)|
| 2176 |144.156`μs`|143.852`μs` `-0.21%`|143.330`μs` `-0.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 2, 'f')|
| 2177 |51.232`μs`|51.842`μs` `1.19%`|50.940`μs` `-0.57%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 2, 'f')|
| 2178 |59.055`μs`|58.737`μs` `-0.54%`|58.718`μs` `-0.57%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'object'>)|
| 2179 |48.680`μs`|56.446`μs` `15.95%`|48.404`μs` `-0.57%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 4, 'D')|
| 2180 |38.711`μs`|38.658`μs` `-0.14%`|38.497`μs` `-0.55%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 1, 'd')|
| 2181 |1.231`ms`|1.237`ms` `0.45%`|1.225`ms` `-0.55%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 2, 'd')|
| 2182 |10.906`μs`|11.120`μs` `1.97%`|10.847`μs` `-0.54%`|bench_io.Copy.time_strided_copy('int8')|
| 2183 |9.018`ms`|9.036`ms` `0.20%`|8.969`ms` `-0.54%`|bench_core.CorrConv.time_convolve(100000, 100, 'full')|
| 2184 |981.394`μs`|998.055`μs` `1.70%`|976.176`μs` `-0.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 4, 'f')|
| 2185 |21.419`μs`|22.050`μs` `2.95%`|21.305`μs` `-0.53%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'longfloat')|
| 2186 |1.984`ms`|2.052`ms` `3.39%`|1.974`ms` `-0.53%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 1, 'f')|
| 2187 |79.877`μs`|81.083`μs` `1.51%`|79.461`μs` `-0.52%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 1, 'd')|
| 2188 |4.043`μs`|4.133`μs` `2.22%`|4.022`μs` `-0.52%`|bench_itemselection.PutMask.time_dense(True, 'complex128')|
| 2189 |103.248`ms`|104.018`ms` `0.75%`|102.722`ms` `-0.51%`|bench_core.CorrConv.time_convolve(100000, 1000, 'full')|
| 2190 |392.189`μs`|407.575`μs` `3.92%`|390.207`μs` `-0.51%`|bench_function_base.Sort.time_sort('quick', 'int16', ('random',))|
| 2191 |126.854`μs`|129.227`μs` `1.87%`|126.214`μs` `-0.50%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 2, 'd')|
| 2192 |379.700`ms`|390.514`ms` `2.85%`|377.787`ms` `-0.50%`|bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'object'>)|
| 2193 |785.519`μs`|839.686`μs` `6.90%`|781.579`μs` `-0.50%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'bool'>)|
| 2194 |2.231`ms`|2.232`ms` `0.08%`|2.220`ms` `-0.50%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 1, 'd')|
| 2195 |34.553`μs`|45.986`μs` `33.09%`|34.382`μs` `-0.49%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int64'>, -43)|
| 2196 |647.825`μs`|645.756`μs` `-0.32%`|644.631`μs` `-0.49%`|bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint8'>, 64])|
| 2197 |102.205`μs`|199.682`μs` `95.37%`|101.703`μs` `-0.49%`|bench_lib.Nan.time_nanmax(200000, 90.0)|
| 2198 |54.388`μs`|55.222`μs` `1.53%`|54.122`μs` `-0.49%`|bench_lib.Nan.time_nanargmin(200, 50.0)|
| 2199 |938.351`μs`|944.592`μs` `0.67%`|933.759`μs` `-0.49%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 2, 'f')|
| 2200 |8.949`ms`|8.970`ms` `0.24%`|8.905`ms` `-0.49%`|bench_core.CorrConv.time_convolve(100000, 100, 'valid')|
| 2201 |373.031`μs`|372.331`μs` `-0.19%`|371.228`μs` `-0.48%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 4, 'f')|
| 2202 |2.657`μs`|2.693`μs` `1.35%`|2.644`μs` `-0.48%`|bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype(array([5]))|
| 2203 |59.800`μs`|60.096`μs` `0.50%`|59.517`μs` `-0.47%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 2, 'f')|
| 2204 |74.266`μs`|75.372`μs` `1.49%`|73.919`μs` `-0.47%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 4, 'f')|
| 2205 |103.582`ms`|103.709`ms` `0.12%`|103.106`ms` `-0.46%`|bench_core.CorrConv.time_correlate(100000, 1000, 'full')|
| 2206 |86.575`μs`|127.912`μs` `47.75%`|86.178`μs` `-0.46%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 1, 'd')|
| 2207 |3.514`ms`|3.541`ms` `0.76%`|3.498`ms` `-0.46%`|bench_ufunc.UFunc.time_ufunc_types('log1p')|
| 2208 |2.167`ms`|2.196`ms` `1.34%`|2.157`ms` `-0.45%`|bench_io.LoadtxtUseColsCSV.time_loadtxt_usecols_csv([1, 3, 5, 7])|
| 2209 |344.785`μs`|343.291`μs` `-0.43%`|343.224`μs` `-0.45%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 2, 'f')|
| 2210 |20.539`μs`|20.595`μs` `0.27%`|20.447`μs` `-0.45%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'numpy.int8'>)|
| 2211 |217.612`μs`|218.176`μs` `0.26%`|216.640`μs` `-0.45%`|bench_ufunc.UFunc.time_ufunc_types('logical_not')|
| 2212 |684.308`μs`|684.381`μs` `0.01%`|681.288`μs` `-0.44%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 2, 'd')|
| 2213 |1.663`μs`|1.676`μs` `0.80%`|1.656`μs` `-0.44%`|bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'bool'>)|
| 2214 |25.243`ms`|25.193`ms` `-0.20%`|25.132`ms` `-0.44%`|bench_linalg.Eindot.time_dot_trans_atc_a|
| 2215 |898.351`μs`|900.800`μs` `0.27%`|894.425`μs` `-0.44%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 2, 'f')|
| 2216 |71.298`μs`|71.054`μs` `-0.34%`|70.988`μs` `-0.44%`|bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'numpy.int8'>)|
| 2217 |77.974`μs`|77.901`μs` `-0.09%`|77.640`μs` `-0.43%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 2, 'd')|
| 2218 |306.337`μs`|307.836`μs` `0.49%`|305.032`μs` `-0.43%`|bench_function_base.Percentile.time_quartile|
| 2219 |834.631`μs`|856.591`μs` `2.63%`|831.123`μs` `-0.42%`|bench_random.RNG.time_raw('PCG64')|
| 2220 |299.483`μs`|298.473`μs` `-0.34%`|298.225`μs` `-0.42%`|bench_function_base.Sort.time_argsort('quick', 'int16', ('sorted_block', 1000))|
| 2221 |141.755`μs`|142.610`μs` `0.60%`|141.160`μs` `-0.42%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 2, 'f')|
| 2222 |100.846`μs`|102.769`μs` `1.91%`|100.423`μs` `-0.42%`|bench_lib.Nan.time_nanmedian(200, 90.0)|
| 2223 |845.802`μs`|848.222`μs` `0.29%`|842.294`μs` `-0.41%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 4, 'd')|
| 2224 |3.553`ms`|5.943`ms` `67.25%`|3.538`ms` `-0.41%`|bench_linalg.Linalg.time_op('svd', 'int64')|
| 2225 |8.590`μs`|8.566`μs` `-0.28%`|8.554`μs` `-0.41%`|bench_core.UnpackBits.time_unpackbits|
| 2226 |136.089`μs`|135.656`μs` `-0.32%`|135.538`μs` `-0.40%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 2, 'f')|
| 2227 |15.970`μs`|15.985`μs` `0.09%`|15.906`μs` `-0.40%`|bench_io.Copy.time_cont_assign('complex128')|
| 2228 |7.389`ms`|7.407`ms` `0.24%`|7.359`ms` `-0.40%`|bench_ufunc.UFunc.time_ufunc_types('cos')|
| 2229 |13.267`μs`|14.262`μs` `7.50%`|13.214`μs` `-0.40%`|bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'int64')|
| 2230 |19.801`μs`|20.057`μs` `1.30%`|19.723`μs` `-0.39%`|bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 2, 'D')|
| 2231 |107.761`μs`|109.100`μs` `1.24%`|107.346`μs` `-0.39%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 4, 'd')|
| 2232 |14.603`μs`|15.163`μs` `3.83%`|14.547`μs` `-0.38%`|bench_function_base.Sort.time_argsort('merge', 'int16', ('uniform',))|
| 2233 |9.605`μs`|9.717`μs` `1.16%`|9.569`μs` `-0.38%`|bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'float32')|
| 2234 |4.098`μs`|4.104`μs` `0.14%`|4.083`μs` `-0.37%`|bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'numpy.int8'>)|
| 2235 |127.310`μs`|133.439`μs` `4.81%`|126.837`μs` `-0.37%`|bench_shape_base.Block2D.time_block2d((32, 32), 'uint16', (4, 4))|
| 2236 |1.066`ms`|1.067`ms` `0.07%`|1.062`ms` `-0.36%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 1, 'f')|
| 2237 |8.919`ms`|9.001`ms` `0.93%`|8.887`ms` `-0.36%`|bench_core.CorrConv.time_convolve(100000, 100, 'same')|
| 2238 |390.257`μs`|391.379`μs` `0.29%`|388.874`μs` `-0.35%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('str', 100)|
| 2239 |1.906`ms`|1.911`ms` `0.26%`|1.900`ms` `-0.35%`|bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'str'>)|
| 2240 |21.792`μs`|21.839`μs` `0.22%`|21.715`μs` `-0.35%`|bench_ma.UFunc.time_scalar(True, True, 10)|
| 2241 |1.679`μs`|1.698`μs` `1.14%`|1.673`μs` `-0.35%`|bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'numpy.int8'>)|
| 2242 |1.202`ms`|1.208`ms` `0.42%`|1.198`ms` `-0.34%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 1, 'f')|
| 2243 |1.045`μs`|1.057`μs` `1.13%`|1.042`μs` `-0.34%`|bench_scalar.ScalarMath.time_abs('complex128')|
| 2244 |58.575`μs`|59.923`μs` `2.30%`|58.377`μs` `-0.34%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 4, 'f')|
| 2245 |79.150`μs`|79.195`μs` `0.06%`|78.884`μs` `-0.34%`|bench_io.CopyTo.time_copyto_8_sparse|
| 2246 |2.143`ms`|2.332`ms` `8.83%`|2.136`ms` `-0.33%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 1, 'f')|
| 2247 |126.506`ms`|128.745`ms` `1.77%`|126.087`ms` `-0.33%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'object'>)|
| 2248 |23.216`μs`|23.148`μs` `-0.29%`|23.140`μs` `-0.33%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint64'>, 43)|
| 2249 |142.334`μs`|142.687`μs` `0.25%`|141.870`μs` `-0.33%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 1, 'd')|
| 2250 |8.951`ms`|9.173`ms` `2.48%`|8.922`ms` `-0.32%`|bench_core.CorrConv.time_correlate(100000, 100, 'full')|
| 2251 |1.407`ms`|1.435`ms` `1.97%`|1.403`ms` `-0.32%`|bench_lib.Nan.time_nanmean(200000, 0.1)|
| 2252 |1.979`ms`|2.040`ms` `3.08%`|1.972`ms` `-0.32%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 1, 'f')|
| 2253 |2.553`μs`|2.785`μs` `9.08%`|2.545`μs` `-0.32%`|bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), out=array(3.), subok=True, where=True))|
| 2254 |5.327`ms`|5.394`ms` `1.24%`|5.311`ms` `-0.32%`|bench_reduce.AddReduceSeparate.time_reduce(0, 'complex256')|
| 2255 |907.314`ns`|912.341`ns` `0.55%`|904.556`ns` `-0.30%`|bench_scalar.ScalarMath.time_addition('complex128')|
| 2256 |77.405`μs`|77.803`μs` `0.51%`|77.172`μs` `-0.30%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 4, 'f')|
| 2257 |850.533`μs`|861.085`μs` `1.24%`|848.079`μs` `-0.29%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 2, 'd')|
| 2258 |939.973`μs`|938.925`μs` `-0.11%`|937.342`μs` `-0.28%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 1, 'f')|
| 2259 |14.191`μs`|14.558`μs` `2.59%`|14.152`μs` `-0.28%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int32'>, 8)|
| 2260 |583.613`μs`|585.811`μs` `0.38%`|582.033`μs` `-0.27%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 2, 'f')|
| 2261 |1.111`ms`|1.793`ms` `61.48%`|1.108`ms` `-0.27%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 2, 'd')|
| 2262 |1.027`s`|1.030`s` `0.27%`|1.024`s` `-0.27%`|bench_core.CorrConv.time_correlate(100000, 10000, 'same')|
| 2263 |867.242`μs`|897.550`μs` `3.49%`|864.970`μs` `-0.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 2, 'f')|
| 2264 |890.786`μs`|894.050`μs` `0.37%`|888.470`μs` `-0.26%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 4, 'f')|
| 2265 |78.223`μs`|78.102`μs` `-0.15%`|78.023`μs` `-0.26%`|bench_ma.Concatenate.time_it('masked', 2)|
| 2266 |165.027`μs`|165.923`μs` `0.54%`|164.612`μs` `-0.25%`|bench_random.Randint_dtype.time_randint_fast('uint8')|
| 2267 |1.607`ms`|1.721`ms` `7.13%`|1.603`ms` `-0.25%`|bench_indexing.Indexing.time_op('indexes_rand_', 'np.ix_(I, I)', '=1')|
| 2268 |18.427`μs`|18.763`μs` `1.82%`|18.381`μs` `-0.25%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'numpy.int32'>)|
| 2269 |64.351`μs`|65.464`μs` `1.73%`|64.192`μs` `-0.25%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 4, 'f')|
| 2270 |89.633`ms`|90.054`ms` `0.47%`|89.411`ms` `-0.25%`|bench_records.Records.time_fromarrays_w_dtype|
| 2271 |10.052`ms`|10.063`ms` `0.11%`|10.028`ms` `-0.24%`|bench_core.CorrConv.time_convolve(1000, 10000, 'same')|
| 2272 |147.002`μs`|148.717`μs` `1.17%`|146.657`μs` `-0.24%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 1, 'd')|
| 2273 |40.811`ms`|40.941`ms` `0.32%`|40.715`ms` `-0.23%`|bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'object'>)|
| 2274 |123.904`μs`|124.031`μs` `0.10%`|123.616`μs` `-0.23%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 4, 'd')|
| 2275 |101.880`ms`|102.826`ms` `0.93%`|101.661`ms` `-0.21%`|bench_core.CorrConv.time_correlate(100000, 1000, 'valid')|
| 2276 |48.869`μs`|48.823`μs` `-0.09%`|48.765`μs` `-0.21%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 1, 'd')|
| 2277 |3.339`ms`|3.471`ms` `3.96%`|3.332`ms` `-0.21%`|bench_lib.Nan.time_nanmedian(200000, 90.0)|
| 2278 |58.258`μs`|58.240`μs` `-0.03%`|58.141`μs` `-0.20%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 4, 'f')|
| 2279 |38.287`ms`|43.386`ms` `13.32%`|38.211`ms` `-0.20%`|bench_linalg.Eindot.time_dot_a_b|
| 2280 |15.029`ms`|15.161`ms` `0.88%`|15.000`ms` `-0.19%`|bench_io.LoadtxtCSVStructured.time_loadtxt_csv_struct_dtype|
| 2281 |5.009`μs`|5.025`μs` `0.33%`|5.000`μs` `-0.19%`|bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'int16')|
| 2282 |691.239`μs`|700.707`μs` `1.37%`|689.973`μs` `-0.18%`|bench_function_base.Sort.time_argsort('heap', 'int16', ('sorted_block', 1000))|
| 2283 |9.555`μs`|9.657`μs` `1.08%`|9.539`μs` `-0.17%`|bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'complex64')|
| 2284 |34.350`μs`|45.584`μs` `32.70%`|34.298`μs` `-0.15%`|bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int64'>, 43)|
| 2285 |44.514`μs`|45.358`μs` `1.90%`|44.449`μs` `-0.15%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'numpy.int16'>)|
| 2286 |2.000`ms`|2.005`ms` `0.28%`|1.997`ms` `-0.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 2, 'f')|
| 2287 |20.534`μs`|20.524`μs` `-0.05%`|20.505`μs` `-0.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 1, 'f')|
| 2288 |143.328`μs`|143.803`μs` `0.33%`|143.134`μs` `-0.14%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 2, 'f')|
| 2289 |30.885`μs`|31.431`μs` `1.77%`|30.844`μs` `-0.13%`|bench_lib.Nan.time_nancumsum(200, 90.0)|
| 2290 |27.704`μs`|70.567`μs` `154.72%`|27.667`μs` `-0.13%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 1, 'F')|
| 2291 |61.140`ms`|61.168`ms` `0.05%`|61.060`ms` `-0.13%`|bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'object'>)|
| 2292 |23.156`μs`|23.342`μs` `0.81%`|23.127`μs` `-0.13%`|bench_lib.Nan.time_nanmax(200, 2.0)|
| 2293 |1.623`ms`|1.640`ms` `1.05%`|1.621`ms` `-0.12%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'bool'>)|
| 2294 |1.093`ms`|1.112`ms` `1.65%`|1.092`ms` `-0.12%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 1, 'f')|
| 2295 |15.979`μs`|24.881`μs` `55.71%`|15.960`μs` `-0.12%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 2, 'D')|
| 2296 |58.224`μs`|59.444`μs` `2.10%`|58.157`μs` `-0.12%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'object'>)|
| 2297 |1.678`μs`|1.691`μs` `0.80%`|1.676`μs` `-0.11%`|bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'numpy.int32'>)|
| 2298 |21.615`μs`|35.770`μs` `65.49%`|21.591`μs` `-0.11%`|bench_ufunc.CustomScalar.time_divide_scalar2_inplace(<class 'numpy.float64'>)|
| 2299 |6.364`ms`|6.475`ms` `1.74%`|6.357`ms` `-0.11%`|bench_ufunc.UFunc.time_ufunc_types('arcsin')|
| 2300 |34.748`ms`|34.766`ms` `0.05%`|34.712`ms` `-0.10%`|bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('str', 10000)|
| 2301 |335.918`μs`|337.230`μs` `0.39%`|335.577`μs` `-0.10%`|bench_reduce.AddReduceSeparate.time_reduce(1, 'float64')|
| 2302 |589.217`μs`|596.089`μs` `1.17%`|588.644`μs` `-0.10%`|bench_function_base.Sort.time_sort('heap', 'int16', ('random',))|
| 2303 |1.296`ms`|1.307`ms` `0.85%`|1.295`ms` `-0.10%`|bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'numpy.int8'>)|
| 2304 |96.057`μs`|95.992`μs` `-0.07%`|95.974`μs` `-0.09%`|bench_shape_base.Block2D.time_block2d((64, 64), 'uint64', (2, 2))|
| 2305 |252.893`ms`|259.428`ms` `2.58%`|252.684`ms` `-0.08%`|bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'object'>)|
| 2306 |1.650`ms`|1.662`ms` `0.70%`|1.649`ms` `-0.08%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 4, 'd')|
| 2307 |1.042`s`|1.067`s` `2.39%`|1.041`s` `-0.08%`|bench_core.CorrConv.time_convolve(100000, 10000, 'full')|
| 2308 |48.613`μs`|49.148`μs` `1.10%`|48.577`μs` `-0.07%`|bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 2, 'D')|
| 2309 |140.874`μs`|141.271`μs` `0.28%`|140.771`μs` `-0.07%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 1, 'f')|
| 2310 |333.178`ms`|367.779`ms` `10.39%`|332.937`ms` `-0.07%`|bench_io.Savez.time_vb_savez_squares|
| 2311 |1.498`ms`|1.505`ms` `0.47%`|1.497`ms` `-0.06%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 2, 'd')|
| 2312 |5.639`ms`|5.753`ms` `2.03%`|5.636`ms` `-0.05%`|bench_ufunc.UFunc.time_ufunc_types('arcsinh')|
| 2313 |48.706`μs`|48.779`μs` `0.15%`|48.681`μs` `-0.05%`|bench_ufunc_strides.AVX_UFunc_log.time_log(1, 'f')|
| 2314 |79.661`ms`|85.423`ms` `7.23%`|79.625`ms` `-0.05%`|bench_core.VarComplex.time_var(10000000)|
| 2315 |782.815`μs`|795.315`μs` `1.60%`|782.472`μs` `-0.04%`|bench_core.CorrConv.time_convolve(1000, 1000, 'same')|
| 2316 |1.662`μs`|1.713`μs` `3.10%`|1.661`μs` `-0.04%`|bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'numpy.int16'>)|
| 2317 |53.333`μs`|53.503`μs` `0.32%`|53.312`μs` `-0.04%`|bench_lib.Nan.time_nanargmax(200, 0)|
| 2318 |197.287`μs`|199.738`μs` `1.24%`|197.223`μs` `-0.03%`|bench_io.LoadtxtReadUint64Integers.time_read_uint64(550)|
| 2319 |2.274`ms`|2.931`ms` `28.92%`|2.273`ms` `-0.03%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 2, 'd')|
| 2320 |289.129`ms`|299.788`ms` `3.69%`|289.085`ms` `-0.02%`|bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'str'>)|
| 2321 |103.919`μs`|104.264`μs` `0.33%`|103.904`μs` `-0.02%`|bench_function_base.Sort.time_argsort('quick', 'int16', ('reversed',))|
| 2322 |19.515`μs`|20.345`μs` `4.25%`|19.514`μs` `-0.00%`|bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'numpy.int16'>)|
| 2323 |344.778`μs`|349.303`μs` `1.31%`|344.770`μs` `-0.00%`|bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 1, 'f')|


