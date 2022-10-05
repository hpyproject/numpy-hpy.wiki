# Benchmark Machine
* CPU: 2.6 GHz 6-Core Intel Core i7
* OS: Linux 5.19.0-76051900-generic
* RAM: 16GB
* Python: 3.8.5 (patched with [`gh-60074: add new stable API function PyType_FromMetaclass`](https://github.com/python/cpython/pull/93012))
* HPy: 0.0.4

# Results
| No. |benchmarks|cpython-capi-1.22.1|cpython-hpy-capi|cpython-hpy-universal|
| :-- |:--|:--|:--|:--|
| - |average|0.00%|0.25%|0.58%|
| 1 |bench_ufunc_strides.AVX_UFunc_log.time_log(4, 'f')|49.373`μs`|116.583`μs` `136.13%`|115.117`μs` `133.16%`|
| 2 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 1, 'f')|481.552`μs`|1.108`ms` `130.05%`|1.086`ms` `125.55%`|
| 3 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 1, 'f')|432.868`μs`|896.196`μs` `107.04%`|454.304`μs` `4.95%`|
| 4 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 2, 'F')|33.423`μs`|68.582`μs` `105.20%`|34.541`μs` `3.35%`|
| 5 |bench_lib.Nan.time_nanmax(200000, 0.1)|99.430`μs`|201.866`μs` `103.02%`|102.023`μs` `2.61%`|
| 6 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 2, 'f')|1.744`ms`|1.752`ms` `0.45%`|3.390`ms` `94.34%`|
| 7 |bench_lib.Nan.time_nanmax(200000, 0)|102.229`μs`|197.718`μs` `93.41%`|109.683`μs` `7.29%`|
| 8 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 4, 'F')|34.088`μs`|65.925`μs` `93.40%`|34.519`μs` `1.26%`|
| 9 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 2, 'f')|1.737`ms`|1.766`ms` `1.67%`|3.321`ms` `91.14%`|
| 10 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 1, 'f')|1.726`ms`|1.740`ms` `0.82%`|3.257`ms` `88.68%`|
| 11 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 1, 'F')|16.583`μs`|16.862`μs` `1.69%`|31.261`μs` `88.52%`|
| 12 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 4, 'd')|1.119`ms`|1.194`ms` `6.74%`|2.101`ms` `87.77%`|
| 13 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 1, 'd')|1.249`ms`|2.089`ms` `67.19%`|2.271`ms` `81.79%`|
| 14 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 1, 'F')|14.002`μs`|25.266`μs` `80.45%`|23.577`μs` `68.39%`|
| 15 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 1, 'd')|1.197`ms`|1.239`ms` `3.49%`|2.156`ms` `80.10%`|
| 16 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 2, 'f')|1.400`ms`|2.507`ms` `79.04%`|2.481`ms` `77.15%`|
| 17 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 1, 'd')|1.825`ms`|1.851`ms` `1.40%`|3.253`ms` `78.20%`|
| 18 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 2, 'f')|1.731`ms`|1.745`ms` `0.85%`|3.051`ms` `76.29%`|
| 19 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 2, 'f')|1.397`ms`|1.414`ms` `1.16%`|2.434`ms` `74.21%`|
| 20 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 2, 'f')|1.722`ms`|1.745`ms` `1.35%`|2.995`ms` `73.91%`|
| 21 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 2, 'd')|1.743`ms`|1.754`ms` `0.65%`|3.015`ms` `72.97%`|
| 22 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 4, 'd')|1.290`ms`|1.296`ms` `0.45%`|2.223`ms` `72.33%`|
| 23 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 1, 'd')|1.233`ms`|1.248`ms` `1.28%`|2.111`ms` `71.24%`|
| 24 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 4, 'f')|1.428`ms`|1.431`ms` `0.26%`|2.434`ms` `70.50%`|
| 25 |bench_ufunc_strides.AVX_UFunc_log.time_log(1, 'd')|78.722`μs`|134.184`μs` `70.45%`|81.484`μs` `3.51%`|
| 26 |bench_linalg.Linalg.time_op('svd', 'float64')|3.483`ms`|5.935`ms` `70.37%`|3.556`ms` `2.08%`|
| 27 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 1, 'd')|1.254`ms`|1.301`ms` `3.82%`|2.115`ms` `68.70%`|
| 28 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 2, 'F')|14.511`μs`|24.368`μs` `67.93%`|14.726`μs` `1.48%`|
| 29 |bench_linalg.Linalg.time_op('svd', 'int32')|3.540`ms`|5.943`ms` `67.86%`|5.917`ms` `67.13%`|
| 30 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 1, 'D')|14.780`μs`|24.651`μs` `66.79%`|15.082`μs` `2.04%`|
| 31 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 2, 'f')|2.169`ms`|2.181`ms` `0.55%`|3.614`ms` `66.63%`|
| 32 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 2, 'd')|1.310`ms`|1.313`ms` `0.19%`|2.181`ms` `66.50%`|
| 33 |bench_ufunc_strides.AVX_UFunc_log.time_log(2, 'd')|79.869`μs`|132.150`μs` `65.46%`|132.826`μs` `66.31%`|
| 34 |bench_ufunc_strides.AVX_UFunc_log.time_log(4, 'd')|80.255`μs`|131.389`μs` `63.71%`|132.940`μs` `65.65%`|
| 35 |bench_linalg.Linalg.time_op('svd', 'float32')|3.580`ms`|5.927`ms` `65.55%`|3.611`ms` `0.87%`|
| 36 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 2, 'd')|1.298`ms`|2.141`ms` `64.90%`|2.088`ms` `60.82%`|
| 37 |bench_linalg.Linalg.time_op('svd', 'complex128')|7.595`ms`|12.459`ms` `64.04%`|7.780`ms` `2.43%`|
| 38 |bench_linalg.Linalg.time_op('pinv', 'float64')|4.580`ms`|7.473`ms` `63.16%`|4.592`ms` `0.25%`|
| 39 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 4, 'f')|2.258`ms`|2.260`ms` `0.10%`|3.597`ms` `59.31%`|
| 40 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 4, 'd')|1.405`ms`|2.233`ms` `58.90%`|2.219`ms` `57.94%`|
| 41 |bench_linalg.Linalg.time_op('pinv', 'complex64')|9.154`ms`|14.449`ms` `57.85%`|9.260`ms` `1.16%`|
| 42 |bench_linalg.Linalg.time_op('pinv', 'int64')|4.587`ms`|7.223`ms` `57.45%`|4.638`ms` `1.10%`|
| 43 |bench_linalg.Linalg.time_op('svd', 'complex64')|7.684`ms`|12.097`ms` `57.44%`|7.850`ms` `2.16%`|
| 44 |bench_linalg.Linalg.time_op('pinv', 'int16')|4.619`ms`|7.178`ms` `55.38%`|4.641`ms` `0.46%`|
| 45 |bench_linalg.Linalg.time_op('pinv', 'int32')|4.629`ms`|7.177`ms` `55.05%`|4.651`ms` `0.48%`|
| 46 |bench_linalg.Eindot.time_einsum_ijk_jil_kl|30.418`ms`|46.457`ms` `52.73%`|30.799`ms` `1.25%`|
| 47 |bench_linalg.Linalg.time_op('det', 'int32')|262.069`μs`|392.829`μs` `49.90%`|273.315`μs` `4.29%`|
| 48 |bench_random.RNG.time_normal_zig('numpy')|2.082`ms`|3.062`ms` `47.04%`|2.109`ms` `1.28%`|
| 49 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 1, 'd')|2.391`ms`|3.500`ms` `46.40%`|2.400`ms` `0.39%`|
| 50 |bench_core.CorrConv.time_correlate(1000, 10, 'full')|7.029`μs`|10.230`μs` `45.55%`|10.007`μs` `42.38%`|
| 51 |bench_linalg.Linalg.time_op('det', 'int16')|268.322`μs`|388.572`μs` `44.82%`|272.921`μs` `1.71%`|
| 52 |bench_core.CorrConv.time_correlate(1000, 10, 'same')|6.900`μs`|9.989`μs` `44.76%`|9.876`μs` `43.12%`|
| 53 |bench_linalg.Linalg.time_op('det', 'float32')|264.151`μs`|382.304`μs` `44.73%`|277.097`μs` `4.90%`|
| 54 |bench_core.CorrConv.time_correlate(1000, 100, 'same')|91.245`μs`|92.737`μs` `1.64%`|113.531`μs` `24.42%`|
| 55 |bench_core.CorrConv.time_correlate(1000, 100, 'valid')|84.424`μs`|104.863`μs` `24.21%`|104.569`μs` `23.86%`|
| 56 |bench_ufunc.UFunc.time_ufunc_types('tan')|7.917`ms`|7.957`ms` `0.51%`|9.794`ms` `23.71%`|
| 57 |bench_linalg.Einsum.time_einsum_contig_contig(<class 'numpy.float64'>)|170.892`μs`|174.573`μs` `2.15%`|210.568`μs` `23.22%`|
| 58 |bench_lib.Nan.time_nanmax(200, 0)|22.233`μs`|22.652`μs` `1.89%`|27.216`μs` `22.42%`|
| 59 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 1, 'F')|10.139`μs`|12.361`μs` `21.92%`|10.271`μs` `1.31%`|
| 60 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 1, 'd')|61.609`μs`|75.062`μs` `21.84%`|63.828`μs` `3.60%`|
| 61 |bench_random.Randint_dtype.time_randint_fast('uint16')|237.254`μs`|238.202`μs` `0.40%`|287.900`μs` `21.35%`|
| 62 |bench_linalg.Einsum.time_einsum_contig_outstride0(<class 'numpy.float32'>)|89.283`μs`|91.519`μs` `2.50%`|107.870`μs` `20.82%`|
| 63 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 1, 'D')|14.201`μs`|16.950`μs` `19.36%`|16.687`μs` `17.51%`|
| 64 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 2, 'F')|12.320`μs`|13.725`μs` `11.41%`|14.695`μs` `19.27%`|
| 65 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 1, 'F')|10.455`μs`|12.183`μs` `16.53%`|12.417`μs` `18.77%`|
| 66 |bench_function_base.Bincount.time_bincount|338.863`μs`|399.918`μs` `18.02%`|357.176`μs` `5.40%`|
| 67 |bench_scalar.ScalarMath.time_addition_pyint('complex256')|7.225`μs`|8.524`μs` `17.97%`|7.465`μs` `3.32%`|
| 68 |bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), out=array(3.)))|2.369`μs`|2.780`μs` `17.33%`|2.402`μs` `1.41%`|
| 69 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 4, 'd')|206.414`μs`|212.302`μs` `2.85%`|241.886`μs` `17.18%`|
| 70 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 2, 'F')|12.397`μs`|14.464`μs` `16.67%`|13.576`μs` `9.51%`|
| 71 |bench_core.VarComplex.time_var(1000000)|7.779`ms`|9.056`ms` `16.42%`|8.113`ms` `4.30%`|
| 72 |bench_linalg.Einsum.time_einsum_noncon_mul(<class 'numpy.float64'>)|56.871`μs`|66.017`μs` `16.08%`|63.351`μs` `11.40%`|
| 73 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 4, 'f')|1.261`ms`|1.274`ms` `1.04%`|1.463`ms` `16.01%`|
| 74 |bench_linalg.Einsum.time_einsum_contig_contig(<class 'numpy.float32'>)|104.926`μs`|105.913`μs` `0.94%`|121.629`μs` `15.92%`|
| 75 |bench_linalg.Eindot.time_dot_d_dot_b_c|266.095`μs`|306.898`μs` `15.33%`|266.349`μs` `0.10%`|
| 76 |bench_function_base.Sort.time_sort('merge', 'int64', ('reversed',))|15.310`μs`|15.431`μs` `0.79%`|17.652`μs` `15.29%`|
| 77 |bench_lib.Nan.time_nanvar(200000, 2.0)|2.076`ms`|2.121`ms` `2.14%`|2.384`ms` `14.83%`|
| 78 |bench_core.CorrConv.time_correlate(1000, 10000, 'full')|10.247`ms`|10.315`ms` `0.66%`|11.716`ms` `14.33%`|
| 79 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 4, 'd')|108.794`μs`|123.764`μs` `13.76%`|111.477`μs` `2.47%`|
| 80 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint64'>, 95])|324.050`μs`|329.459`μs` `1.67%`|367.246`μs` `13.33%`|
| 81 |bench_ma.Indexing.time_scalar(True, 2, 100)|3.592`μs`|4.067`μs` `13.25%`|3.849`μs` `7.16%`|
| 82 |bench_ma.MA.time_masked_array|17.632`μs`|18.087`μs` `2.59%`|19.887`μs` `12.79%`|
| 83 |bench_core.CorrConv.time_convolve(100000, 1000, 'valid')|102.427`ms`|103.095`ms` `0.65%`|115.202`ms` `12.47%`|
| 84 |bench_linalg.Eindot.time_matmul_a_b|39.354`ms`|41.173`ms` `4.62%`|44.149`ms` `12.18%`|
| 85 |bench_core.CorrConv.time_convolve(50, 1000, 'same')|50.601`μs`|50.835`μs` `0.46%`|56.544`μs` `11.75%`|
| 86 |bench_random.RNG.time_normal_zig('Philox')|1.294`ms`|1.306`ms` `0.95%`|1.446`ms` `11.72%`|
| 87 |bench_ma.Indexing.time_scalar(True, 1, 10)|3.447`μs`|3.736`μs` `8.38%`|3.847`μs` `11.61%`|
| 88 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint32'>, 1535])|326.829`μs`|364.468`μs` `11.52%`|346.907`μs` `6.14%`|
| 89 |bench_random.Randint_dtype.time_randint_slow('uint32')|1.490`ms`|1.545`ms` `3.66%`|1.660`ms` `11.40%`|
| 90 |bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'numpy.int64'>)|19.749`μs`|20.220`μs` `2.38%`|21.983`μs` `11.31%`|
| 91 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 2, 'd')|62.982`μs`|70.061`μs` `11.24%`|63.249`μs` `0.42%`|
| 92 |bench_reduce.AddReduceSeparate.time_reduce(0, 'int64')|487.077`μs`|487.391`μs` `0.06%`|541.330`μs` `11.14%`|
| 93 |bench_random.Randint_dtype.time_randint_slow('uint8')|989.973`μs`|1.012`ms` `2.24%`|1.097`ms` `10.80%`|
| 94 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint16'>, 2047])|255.971`μs`|283.527`μs` `10.77%`|278.810`μs` `8.92%`|
| 95 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint32'>, 2047])|316.298`μs`|329.852`μs` `4.29%`|350.003`μs` `10.66%`|
| 96 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint16'>, 1535])|608.717`μs`|615.153`μs` `1.06%`|671.653`μs` `10.34%`|
| 97 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 1, 'd')|51.333`μs`|56.588`μs` `10.24%`|51.761`μs` `0.83%`|
| 98 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 1, 'f')|51.202`μs`|56.433`μs` `10.22%`|55.684`μs` `8.76%`|
| 99 |bench_ma.Indexing.time_scalar(True, 2, 1000)|3.621`μs`|3.990`μs` `10.20%`|3.834`μs` `5.88%`|
| 100 |bench_scalar.ScalarMath.time_abs('longfloat')|1.055`μs`|1.071`μs` `1.53%`|1.161`μs` `9.99%`|
| 101 |bench_ma.Indexing.time_scalar(True, 2, 10)|3.635`μs`|3.987`μs` `9.67%`|3.673`μs` `1.04%`|
| 102 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint16'>, 2047])|272.428`μs`|274.465`μs` `0.75%`|298.449`μs` `9.55%`|
| 103 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint32'>, 1535])|732.728`μs`|749.186`μs` `2.25%`|802.436`μs` `9.51%`|
| 104 |bench_lib.Nan.time_nanmean(200, 90.0)|79.201`μs`|79.412`μs` `0.27%`|86.666`μs` `9.43%`|
| 105 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 2, 'd')|74.467`μs`|81.433`μs` `9.35%`|75.149`μs` `0.92%`|
| 106 |bench_ma.Indexing.time_1d(False, 2, 100)|15.412`μs`|15.500`μs` `0.57%`|16.843`μs` `9.28%`|
| 107 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint8'>, 64])|978.155`μs`|999.191`μs` `2.15%`|1.069`ms` `9.27%`|
| 108 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint16'>, 1535])|276.505`μs`|284.138`μs` `2.76%`|302.062`μs` `9.24%`|
| 109 |bench_lib.Nan.time_nancumprod(200, 50.0)|34.404`μs`|34.600`μs` `0.57%`|37.582`μs` `9.24%`|
| 110 |bench_lib.Nan.time_nanmean(200, 0.1)|78.253`μs`|79.550`μs` `1.66%`|85.471`μs` `9.22%`|
| 111 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint64'>, 2047])|325.830`μs`|340.420`μs` `4.48%`|355.762`μs` `9.19%`|
| 112 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype(array([5]))|2.609`μs`|2.719`μs` `4.24%`|2.848`μs` `9.16%`|
| 113 |bench_scalar.ScalarMath.time_addition_pyint('complex128')|7.204`μs`|7.864`μs` `9.16%`|7.511`μs` `4.26%`|
| 114 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint32'>, 2047])|440.768`μs`|444.644`μs` `0.88%`|481.025`μs` `9.13%`|
| 115 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 4, 'd')|155.084`μs`|157.141`μs` `1.33%`|169.235`μs` `9.12%`|
| 116 |bench_random.RNG.time_raw('numpy')|317.800`μs`|346.587`μs` `9.06%`|339.533`μs` `6.84%`|
| 117 |bench_ma.Indexing.time_1d(True, 2, 100)|16.869`μs`|16.958`μs` `0.53%`|18.388`μs` `9.01%`|
| 118 |bench_lib.Nan.time_nancumprod(200000, 0)|1.505`ms`|1.640`ms` `8.93%`|1.511`ms` `0.37%`|
| 119 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'numpy.int32'>)|4.624`ms`|4.837`ms` `4.60%`|5.027`ms` `8.71%`|
| 120 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 2, 'D')|18.948`μs`|20.588`μs` `8.66%`|19.996`μs` `5.53%`|
| 121 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'int16')|8.574`μs`|8.711`μs` `1.59%`|9.302`μs` `8.49%`|
| 122 |bench_core.Temporaries.time_mid2|161.193`μs`|162.382`μs` `0.74%`|174.869`μs` `8.48%`|
| 123 |bench_ma.Indexing.time_0d(True, 1, 100)|16.706`μs`|18.119`μs` `8.46%`|17.423`μs` `4.29%`|
| 124 |bench_core.PackBits.time_packbits_axis1(<class 'bool'>)|43.417`μs`|46.144`μs` `6.28%`|47.081`μs` `8.44%`|
| 125 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 1, 'f')|52.699`μs`|53.687`μs` `1.88%`|57.063`μs` `8.28%`|
| 126 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint32'>, 1535])|436.508`μs`|439.900`μs` `0.78%`|472.484`μs` `8.24%`|
| 127 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 4, 'f')|151.290`μs`|156.339`μs` `3.34%`|163.566`μs` `8.11%`|
| 128 |bench_function_base.Sort.time_sort('heap', 'int64', ('random',))|709.560`μs`|712.040`μs` `0.35%`|767.107`μs` `8.11%`|
| 129 |bench_ma.Indexing.time_scalar(False, 1, 1000)|3.789`μs`|4.088`μs` `7.90%`|3.858`μs` `1.84%`|
| 130 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 1, 'f')|139.096`μs`|139.675`μs` `0.42%`|149.994`μs` `7.84%`|
| 131 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint64'>, 1535])|739.121`μs`|795.079`μs` `7.57%`|796.829`μs` `7.81%`|
| 132 |bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs(1)|2.942`μs`|2.993`μs` `1.71%`|3.172`μs` `7.80%`|
| 133 |bench_random.RNG.time_normal_zig('SFC64')|894.600`μs`|929.327`μs` `3.88%`|964.327`μs` `7.79%`|
| 134 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint16'>, 2047])|351.407`μs`|354.907`μs` `1.00%`|378.520`μs` `7.72%`|
| 135 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 2, 'd')|173.152`μs`|179.176`μs` `3.48%`|186.420`μs` `7.66%`|
| 136 |bench_linalg.Einsum.time_einsum_noncon_outer(<class 'numpy.float32'>)|4.033`ms`|4.158`ms` `3.09%`|4.340`ms` `7.61%`|
| 137 |bench_shape_base.Block.time_3d(10, 'copy')|55.581`μs`|57.081`μs` `2.70%`|59.730`μs` `7.46%`|
| 138 |bench_random.RNG.time_32bit('PCG64')|264.005`μs`|264.695`μs` `0.26%`|283.640`μs` `7.44%`|
| 139 |bench_random.Randint_dtype.time_randint_slow('uint16')|1.190`ms`|1.221`ms` `2.60%`|1.277`ms` `7.31%`|
| 140 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 2, 'f')|2.146`ms`|2.302`ms` `7.25%`|2.177`ms` `1.45%`|
| 141 |bench_lib.Nan.time_nancumprod(200000, 0.1)|1.532`ms`|1.642`ms` `7.20%`|1.574`ms` `2.75%`|
| 142 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint16'>, 95])|314.749`μs`|316.885`μs` `0.68%`|337.358`μs` `7.18%`|
| 143 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 1, 'D')|16.452`μs`|17.405`μs` `5.79%`|17.623`μs` `7.12%`|
| 144 |bench_random.Randint_dtype.time_randint_fast('uint32')|312.551`μs`|316.389`μs` `1.23%`|334.777`μs` `7.11%`|
| 145 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 2, 'f')|56.008`μs`|58.237`μs` `3.98%`|59.982`μs` `7.09%`|
| 146 |bench_lib.Nan.time_nanmax(200, 90.0)|22.498`μs`|22.882`μs` `1.71%`|24.091`μs` `7.08%`|
| 147 |bench_ma.Indexing.time_scalar(False, 2, 1000)|3.913`μs`|4.189`μs` `7.05%`|4.090`μs` `4.53%`|
| 148 |bench_lib.Nan.time_nanmin(200, 0)|22.583`μs`|22.976`μs` `1.74%`|24.168`μs` `7.02%`|
| 149 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint16'>, 1535])|266.172`μs`|269.246`μs` `1.15%`|284.753`μs` `6.98%`|
| 150 |bench_core.CorrConv.time_convolve(50, 100, 'same')|13.709`μs`|14.654`μs` `6.89%`|13.808`μs` `0.72%`|
| 151 |bench_shape_base.Block.time_3d(1, 'copy')|12.838`μs`|13.040`μs` `1.58%`|13.722`μs` `6.88%`|
| 152 |bench_lib.Nan.time_nanvar(200000, 90.0)|2.860`ms`|2.898`ms` `1.33%`|3.057`ms` `6.88%`|
| 153 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 1, 'd')|80.980`μs`|83.292`μs` `2.86%`|86.541`μs` `6.87%`|
| 154 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint16'>, 1535])|359.123`μs`|363.093`μs` `1.11%`|383.676`μs` `6.84%`|
| 155 |bench_io.Copy.time_strided_assign('int16')|5.643`μs`|5.678`μs` `0.63%`|6.021`μs` `6.70%`|
| 156 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 2, 'F')|10.397`μs`|10.592`μs` `1.87%`|11.089`μs` `6.65%`|
| 157 |bench_shape_base.Block2D.time_block2d((32, 32), 'uint32', (2, 2))|60.253`μs`|60.587`μs` `0.55%`|64.260`μs` `6.65%`|
| 158 |bench_array_coercion.ArrayCoercionSmall.time_array(5)|912.790`ns`|914.961`ns` `0.24%`|973.450`ns` `6.65%`|
| 159 |bench_lib.Nan.time_nancumprod(200000, 50.0)|2.625`ms`|2.724`ms` `3.78%`|2.796`ms` `6.52%`|
| 160 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'numpy.int32'>)|48.991`μs`|52.163`μs` `6.47%`|50.166`μs` `2.40%`|
| 161 |bench_lib.Nan.time_nanargmax(200000, 0)|1.141`ms`|1.142`ms` `0.07%`|1.215`ms` `6.45%`|
| 162 |bench_ma.Indexing.time_scalar(False, 1, 100)|3.812`μs`|4.058`μs` `6.44%`|3.859`μs` `1.23%`|
| 163 |bench_linalg.Einsum.time_einsum_noncon_mul(<class 'numpy.float32'>)|57.151`μs`|60.797`μs` `6.38%`|57.992`μs` `1.47%`|
| 164 |bench_lib.Nan.time_nancumprod(200000, 2.0)|1.619`ms`|1.644`ms` `1.55%`|1.721`ms` `6.31%`|
| 165 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 4, 'd')|94.558`μs`|98.346`μs` `4.01%`|100.505`μs` `6.29%`|
| 166 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 1, 'f')|356.290`μs`|378.652`μs` `6.28%`|359.387`μs` `0.87%`|
| 167 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 4, 'f')|150.668`μs`|151.084`μs` `0.28%`|160.085`μs` `6.25%`|
| 168 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'numpy.int64'>)|20.513`μs`|20.764`μs` `1.22%`|21.795`μs` `6.25%`|
| 169 |bench_ufunc.UFunc.time_ufunc_types('frexp')|758.130`μs`|805.046`μs` `6.19%`|797.079`μs` `5.14%`|
| 170 |bench_ma.Indexing.time_scalar(True, 1, 1000)|3.482`μs`|3.697`μs` `6.17%`|3.494`μs` `0.35%`|
| 171 |bench_ma.Indexing.time_scalar(False, 2, 10)|3.905`μs`|4.146`μs` `6.15%`|3.995`μs` `2.30%`|
| 172 |bench_linalg.Einsum.time_einsum_sum_mul(<class 'numpy.float64'>)|61.641`μs`|63.491`μs` `3.00%`|65.413`μs` `6.12%`|
| 173 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 4, 'd')|192.442`μs`|204.208`μs` `6.11%`|195.864`μs` `1.78%`|
| 174 |bench_ma.Indexing.time_scalar(True, 1, 100)|3.480`μs`|3.692`μs` `6.10%`|3.513`μs` `0.95%`|
| 175 |bench_scalar.ScalarMath.time_abs('int32')|1.025`μs`|1.061`μs` `3.50%`|1.087`μs` `6.10%`|
| 176 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('complex128', 100000)|28.963`ms`|30.720`ms` `6.07%`|29.145`ms` `0.63%`|
| 177 |bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'object'>)|45.241`μs`|46.479`μs` `2.74%`|47.986`μs` `6.07%`|
| 178 |bench_lib.Nan.time_nanprod(200, 50.0)|38.871`μs`|39.460`μs` `1.52%`|41.223`μs` `6.05%`|
| 179 |bench_function_base.Sort.time_sort('heap', 'float64', ('sorted_block', 10))|608.511`μs`|609.682`μs` `0.19%`|644.741`μs` `5.95%`|
| 180 |bench_linalg.Einsum.time_einsum_noncon_sum_mul2(<class 'numpy.float64'>)|64.504`μs`|65.541`μs` `1.61%`|68.293`μs` `5.87%`|
| 181 |bench_ma.Indexing.time_scalar(False, 2, 100)|3.921`μs`|4.149`μs` `5.83%`|3.960`μs` `1.02%`|
| 182 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 2, 'f')|51.402`μs`|54.365`μs` `5.76%`|54.396`μs` `5.82%`|
| 183 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 1, 'd')|39.871`μs`|42.181`μs` `5.80%`|40.781`μs` `2.28%`|
| 184 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 1, 'f')|34.298`μs`|34.338`μs` `0.12%`|36.277`μs` `5.77%`|
| 185 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 1, 'f')|103.876`μs`|109.849`μs` `5.75%`|105.136`μs` `1.21%`|
| 186 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 4, 'f')|154.205`μs`|162.955`μs` `5.67%`|158.876`μs` `3.03%`|
| 187 |bench_lib.Nan.time_nanmax(200, 50.0)|22.496`μs`|22.790`μs` `1.30%`|23.771`μs` `5.67%`|
| 188 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 2, 'f')|143.342`μs`|151.378`μs` `5.61%`|147.082`μs` `2.61%`|
| 189 |bench_function_base.Sort.time_argsort('quick', 'int64', ('sorted_block', 100))|425.476`μs`|449.264`μs` `5.59%`|428.104`μs` `0.62%`|
| 190 |bench_ma.Indexing.time_0d(True, 2, 100)|16.717`μs`|17.014`μs` `1.78%`|17.645`μs` `5.55%`|
| 191 |bench_lib.Nan.time_nanstd(200000, 90.0)|2.863`ms`|2.903`ms` `1.40%`|3.022`ms` `5.55%`|
| 192 |bench_lib.Nan.time_nancumsum(200000, 90.0)|2.031`ms`|2.144`ms` `5.54%`|2.050`ms` `0.92%`|
| 193 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 1, 'f')|144.965`μs`|145.366`μs` `0.28%`|152.988`μs` `5.53%`|
| 194 |bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs(5)|1.707`μs`|1.721`μs` `0.80%`|1.801`μs` `5.51%`|
| 195 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'numpy.int16'>)|59.381`μs`|62.623`μs` `5.46%`|62.162`μs` `4.68%`|
| 196 |bench_ma.UFunc.time_scalar(False, True, 10)|35.777`μs`|37.716`μs` `5.42%`|35.906`μs` `0.36%`|
| 197 |bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'numpy.int32'>)|45.640`μs`|46.496`μs` `1.88%`|48.109`μs` `5.41%`|
| 198 |bench_lib.Nan.time_nancumsum(200000, 0.1)|1.530`ms`|1.613`ms` `5.41%`|1.573`ms` `2.84%`|
| 199 |bench_linalg.Einsum.time_einsum_noncon_multiply(<class 'numpy.float64'>)|156.551`μs`|164.382`μs` `5.00%`|164.941`μs` `5.36%`|
| 200 |bench_scalar.ScalarMath.time_power_of_two('complex128')|8.166`μs`|8.526`μs` `4.41%`|8.596`μs` `5.26%`|
| 201 |bench_function_base.Sort.time_sort('quick', 'float64', ('sorted_block', 10))|388.607`μs`|393.234`μs` `1.19%`|409.064`μs` `5.26%`|
| 202 |bench_lib.Nan.time_nansum(200, 50.0)|35.897`μs`|37.786`μs` `5.26%`|36.166`μs` `0.75%`|
| 203 |bench_function_base.Sort.time_argsort('quick', 'float64', ('reversed',))|116.974`μs`|117.197`μs` `0.19%`|123.084`μs` `5.22%`|
| 204 |bench_linalg.Einsum.time_einsum_noncon_contig_outstride0(<class 'numpy.float64'>)|37.927`μs`|38.304`μs` `1.00%`|39.906`μs` `5.22%`|
| 205 |bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'numpy.int16'>)|269.346`μs`|272.269`μs` `1.09%`|283.372`μs` `5.21%`|
| 206 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint32'>, 1535])|273.505`μs`|277.964`μs` `1.63%`|287.678`μs` `5.18%`|
| 207 |bench_scalar.ScalarMath.time_power_of_two('complex256')|8.196`μs`|8.608`μs` `5.03%`|8.331`μs` `1.65%`|
| 208 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 4, 'f')|2.338`ms`|2.453`ms` `4.94%`|2.363`ms` `1.08%`|
| 209 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 2, 'd')|76.187`μs`|77.320`μs` `1.49%`|79.934`μs` `4.92%`|
| 210 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 2, 'd')|944.268`μs`|952.426`μs` `0.86%`|990.343`μs` `4.88%`|
| 211 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 2, 'd')|48.562`μs`|50.915`μs` `4.85%`|49.000`μs` `0.90%`|
| 212 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 1, 'd')|122.421`μs`|128.342`μs` `4.84%`|122.632`μs` `0.17%`|
| 213 |bench_random.Randint.time_randint_fast|323.638`μs`|329.170`μs` `1.71%`|339.200`μs` `4.81%`|
| 214 |bench_overrides.ArrayFunction.time_mock_concatenate_duck|1.199`μs`|1.207`μs` `0.71%`|1.256`μs` `4.78%`|
| 215 |bench_reduce.MinMax.time_min(<class 'numpy.float32'>)|14.492`μs`|14.720`μs` `1.57%`|15.184`μs` `4.77%`|
| 216 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 1, 'f')|434.704`μs`|455.400`μs` `4.76%`|434.712`μs` `0.00%`|
| 217 |bench_ma.Indexing.time_0d(False, 1, 100)|15.271`μs`|15.376`μs` `0.69%`|15.996`μs` `4.75%`|
| 218 |bench_linalg.Linalg.time_op('norm', 'int16')|82.286`μs`|86.182`μs` `4.74%`|83.571`μs` `1.56%`|
| 219 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint64'>, 95])|427.950`μs`|431.824`μs` `0.91%`|448.200`μs` `4.73%`|
| 220 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 4, 'D')|27.836`μs`|29.151`μs` `4.73%`|28.908`μs` `3.85%`|
| 221 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 1, 'F')|9.854`μs`|9.905`μs` `0.52%`|10.312`μs` `4.65%`|
| 222 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 1, 'f')|42.781`μs`|44.089`μs` `3.06%`|44.760`μs` `4.63%`|
| 223 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 1, 'd')|145.640`μs`|152.319`μs` `4.59%`|148.604`μs` `2.04%`|
| 224 |bench_lib.Nan.time_nanmedian(200, 2.0)|94.171`μs`|94.262`μs` `0.10%`|98.469`μs` `4.56%`|
| 225 |bench_function_base.Sort.time_sort('quick', 'float64', ('sorted_block', 1000))|300.261`μs`|301.370`μs` `0.37%`|313.867`μs` `4.53%`|
| 226 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint64'>, 2047])|317.812`μs`|324.711`μs` `2.17%`|332.200`μs` `4.53%`|
| 227 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 2, 'd')|98.337`μs`|100.593`μs` `2.29%`|102.788`μs` `4.53%`|
| 228 |bench_ufunc.UFunc.time_ufunc_types('greater')|575.511`μs`|581.394`μs` `1.02%`|601.311`μs` `4.48%`|
| 229 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint64'>, 2047])|430.604`μs`|431.129`μs` `0.12%`|449.879`μs` `4.48%`|
| 230 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'numpy.int16'>)|47.755`μs`|49.878`μs` `4.45%`|48.651`μs` `1.88%`|
| 231 |bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'numpy.int64'>)|1.956`ms`|1.962`ms` `0.30%`|2.042`ms` `4.42%`|
| 232 |bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), out=(array(3.),)))|2.337`μs`|2.440`μs` `4.40%`|2.366`μs` `1.23%`|
| 233 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 1, 'f')|33.627`μs`|35.099`μs` `4.38%`|33.788`μs` `0.48%`|
| 234 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 1, 'd')|119.661`μs`|124.851`μs` `4.34%`|124.246`μs` `3.83%`|
| 235 |bench_random.RNG.time_raw('MT19937')|951.836`μs`|992.827`μs` `4.31%`|992.555`μs` `4.28%`|
| 236 |bench_function_base.Sort.time_argsort('quick', 'int16', ('sorted_block', 10))|404.169`μs`|408.985`μs` `1.19%`|421.562`μs` `4.30%`|
| 237 |bench_ma.Indexing.time_scalar(False, 1, 10)|3.812`μs`|3.975`μs` `4.28%`|3.902`μs` `2.34%`|
| 238 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 4, 'f')|57.460`μs`|58.355`μs` `1.56%`|59.906`μs` `4.26%`|
| 239 |bench_lib.Nan.time_nanvar(200000, 0.1)|1.938`ms`|1.958`ms` `1.05%`|2.020`ms` `4.22%`|
| 240 |bench_scalar.ScalarMath.time_multiplication('float32')|914.629`ns`|953.208`ns` `4.22%`|929.173`ns` `1.59%`|
| 241 |bench_lib.Nan.time_nanmin(200, 0.1)|22.137`μs`|22.676`μs` `2.43%`|23.070`μs` `4.21%`|
| 242 |bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'bool'>)|1.603`ms`|1.670`ms` `4.21%`|1.616`ms` `0.85%`|
| 243 |bench_scalar.ScalarMath.time_abs('int64')|1.033`μs`|1.058`μs` `2.38%`|1.077`μs` `4.17%`|
| 244 |bench_linalg.Einsum.time_einsum_sum_mul(<class 'numpy.float32'>)|58.957`μs`|61.406`μs` `4.15%`|60.302`μs` `2.28%`|
| 245 |bench_ufunc.UFunc.time_ufunc_types('bitwise_xor')|39.516`μs`|39.726`μs` `0.53%`|41.145`μs` `4.12%`|
| 246 |bench_scalar.ScalarMath.time_power_of_two('int64')|5.300`μs`|5.514`μs` `4.02%`|5.517`μs` `4.09%`|
| 247 |bench_linalg.Einsum.time_einsum_noncon_sum_mul(<class 'numpy.float32'>)|62.188`μs`|62.273`μs` `0.14%`|64.692`μs` `4.03%`|
| 248 |bench_ma.Indexing.time_0d(True, 2, 10)|16.954`μs`|17.489`μs` `3.15%`|17.633`μs` `4.00%`|
| 249 |bench_core.CorrConv.time_convolve(50, 100, 'valid')|11.942`μs`|12.416`μs` `3.97%`|12.087`μs` `1.21%`|
| 250 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 1, 'd')|477.768`μs`|496.641`μs` `3.95%`|489.459`μs` `2.45%`|
| 251 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 2, 'f')|2.054`ms`|2.065`ms` `0.50%`|2.136`ms` `3.95%`|
| 252 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'numpy.int64'>)|53.099`μs`|55.191`μs` `3.94%`|54.046`μs` `1.78%`|
| 253 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 2, 'd')|151.749`μs`|157.717`μs` `3.93%`|155.155`μs` `2.24%`|
| 254 |bench_linalg.Einsum.time_einsum_noncon_multiply(<class 'numpy.float32'>)|115.207`μs`|119.728`μs` `3.92%`|119.688`μs` `3.89%`|
| 255 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 2, 'f')|60.039`μs`|62.392`μs` `3.92%`|60.545`μs` `0.84%`|
| 256 |bench_lib.Unique.time_unique(200, 0.1)|30.893`μs`|31.595`μs` `2.27%`|32.103`μs` `3.92%`|
| 257 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 4, 'f')|923.226`μs`|948.801`μs` `2.77%`|959.342`μs` `3.91%`|
| 258 |bench_lib.Nan.time_nanstd(200, 0)|163.929`μs`|165.739`μs` `1.10%`|170.300`μs` `3.89%`|
| 259 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'float32')|9.514`μs`|9.882`μs` `3.86%`|9.554`μs` `0.42%`|
| 260 |bench_linalg.Einsum.time_einsum_noncon_contig_contig(<class 'numpy.float32'>)|44.608`μs`|45.071`μs` `1.04%`|46.315`μs` `3.83%`|
| 261 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 4, 'F')|17.357`μs`|17.510`μs` `0.88%`|18.019`μs` `3.81%`|
| 262 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 1, 'd')|53.466`μs`|54.003`μs` `1.00%`|55.501`μs` `3.81%`|
| 263 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'object'>)|253.052`ms`|262.578`ms` `3.76%`|254.218`ms` `0.46%`|
| 264 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 1, 'd')|58.631`μs`|60.814`μs` `3.72%`|59.050`μs` `0.72%`|
| 265 |bench_scalar.ScalarMath.time_abs('int16')|1.037`μs`|1.069`μs` `3.13%`|1.075`μs` `3.70%`|
| 266 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 2, 'f')|933.518`μs`|937.175`μs` `0.39%`|968.009`μs` `3.69%`|
| 267 |bench_ma.Indexing.time_0d(False, 2, 100)|15.502`μs`|15.532`μs` `0.19%`|16.075`μs` `3.69%`|
| 268 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 4, 'd')|182.799`μs`|184.053`μs` `0.69%`|189.531`μs` `3.68%`|
| 269 |bench_array_coercion.ArrayCoercionSmall.time_asarray(1)|966.123`ns`|1.002`μs` `3.67%`|983.448`ns` `1.79%`|
| 270 |bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'numpy.int16'>)|1.324`ms`|1.371`ms` `3.57%`|1.373`ms` `3.65%`|
| 271 |bench_function_base.Sort.time_argsort('heap', 'int16', ('reversed',))|545.152`μs`|564.795`μs` `3.60%`|547.058`μs` `0.35%`|
| 272 |bench_function_base.Sort.time_argsort('merge', 'float64', ('uniform',))|20.297`μs`|20.618`μs` `1.58%`|21.028`μs` `3.60%`|
| 273 |bench_scalar.ScalarMath.time_power_of_two('int32')|55.330`μs`|55.848`μs` `0.94%`|57.323`μs` `3.60%`|
| 274 |bench_function_base.Sort.time_argsort('heap', 'float64', ('sorted_block', 10))|734.335`μs`|760.721`μs` `3.59%`|740.543`μs` `0.85%`|
| 275 |bench_ma.Indexing.time_1d(True, 2, 1000)|17.410`μs`|17.712`μs` `1.74%`|18.030`μs` `3.56%`|
| 276 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 1, 'f')|847.203`μs`|867.883`μs` `2.44%`|877.354`μs` `3.56%`|
| 277 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'complex64')|19.529`μs`|19.544`μs` `0.08%`|20.223`μs` `3.55%`|
| 278 |bench_io.Copy.time_memcpy('complex64')|8.557`μs`|8.723`μs` `1.94%`|8.861`μs` `3.55%`|
| 279 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint64'>, 95])|312.584`μs`|313.836`μs` `0.40%`|323.594`μs` `3.52%`|
| 280 |bench_ma.UFunc.time_scalar(False, False, 100)|26.653`μs`|26.954`μs` `1.13%`|27.583`μs` `3.49%`|
| 281 |bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray(5)|1.276`μs`|1.291`μs` `1.21%`|1.320`μs` `3.48%`|
| 282 |bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'numpy.int16'>)|59.874`μs`|61.946`μs` `3.46%`|61.766`μs` `3.16%`|
| 283 |bench_array_coercion.ArrayCoercionSmall.time_asarray(5)|861.660`ns`|887.779`ns` `3.03%`|891.429`ns` `3.45%`|
| 284 |bench_lib.Nan.time_nanmax(200, 0.1)|22.904`μs`|23.042`μs` `0.60%`|23.687`μs` `3.42%`|
| 285 |bench_lib.Nan.time_nanmean(200000, 90.0)|1.899`ms`|1.963`ms` `3.42%`|1.950`ms` `2.73%`|
| 286 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 4, 'd')|161.442`μs`|166.952`μs` `3.41%`|163.735`μs` `1.42%`|
| 287 |bench_reduce.MinMax.time_max(<class 'numpy.float32'>)|14.431`μs`|14.921`μs` `3.40%`|14.854`μs` `2.94%`|
| 288 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'numpy.int32'>)|63.922`μs`|66.090`μs` `3.39%`|64.705`μs` `1.23%`|
| 289 |bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'numpy.int16'>)|3.981`ms`|4.083`ms` `2.58%`|4.116`ms` `3.39%`|
| 290 |bench_ma.Indexing.time_1d(False, 1, 10)|15.002`μs`|15.269`μs` `1.78%`|15.510`μs` `3.39%`|
| 291 |bench_linalg.Einsum.time_einsum_noncon_sum_mul(<class 'numpy.float64'>)|64.642`μs`|65.431`μs` `1.22%`|66.830`μs` `3.38%`|
| 292 |bench_lib.Nan.time_nanmin(200, 90.0)|22.498`μs`|22.636`μs` `0.61%`|23.251`μs` `3.35%`|
| 293 |bench_lib.Nan.time_nanmin(200, 2.0)|22.516`μs`|22.814`μs` `1.33%`|23.267`μs` `3.34%`|
| 294 |bench_scalar.ScalarMath.time_addition_pyint('int64')|4.969`μs`|5.135`μs` `3.33%`|5.090`μs` `2.44%`|
| 295 |bench_ufunc.Custom.time_and_bool|2.788`μs`|2.832`μs` `1.59%`|2.880`μs` `3.33%`|
| 296 |bench_ma.UFunc.time_1d(True, False, 100)|65.011`μs`|67.173`μs` `3.33%`|65.796`μs` `1.21%`|
| 297 |bench_io.Copy.time_memcpy('int16')|2.448`μs`|2.489`μs` `1.67%`|2.529`μs` `3.31%`|
| 298 |bench_io.Copy.time_memcpy('float32')|4.076`μs`|4.211`μs` `3.31%`|4.142`μs` `1.63%`|
| 299 |bench_scalar.ScalarMath.time_power_of_two('float64')|8.331`μs`|8.606`μs` `3.30%`|8.530`μs` `2.39%`|
| 300 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 4, 'd')|2.948`ms`|2.963`ms` `0.52%`|3.045`ms` `3.30%`|
| 301 |bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'numpy.int64'>)|49.097`μs`|50.709`μs` `3.28%`|50.259`μs` `2.37%`|
| 302 |bench_core.UnpackBits.time_unpackbits_little|9.209`μs`|9.511`μs` `3.27%`|9.507`μs` `3.23%`|
| 303 |bench_itemselection.PutMask.time_sparse(False, 'complex128')|3.957`μs`|4.086`μs` `3.27%`|3.979`μs` `0.56%`|
| 304 |bench_core.CorrConv.time_convolve(100000, 10, 'valid')|265.560`μs`|274.210`μs` `3.26%`|270.592`μs` `1.89%`|
| 305 |bench_function_base.Sort.time_sort('quick', 'int64', ('sorted_block', 10))|340.303`μs`|341.487`μs` `0.35%`|351.343`μs` `3.24%`|
| 306 |bench_ma.Indexing.time_0d(True, 1, 10)|16.671`μs`|16.849`μs` `1.07%`|17.209`μs` `3.23%`|
| 307 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 1, 'd')|162.271`μs`|163.524`μs` `0.77%`|167.481`μs` `3.21%`|
| 308 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 2, 'd')|1.451`ms`|1.474`ms` `1.59%`|1.498`ms` `3.20%`|
| 309 |bench_ma.UFunc.time_2d(True, False, 1000)|3.820`ms`|3.894`ms` `1.94%`|3.942`ms` `3.19%`|
| 310 |bench_function_base.Sort.time_argsort('merge', 'int16', ('reversed',))|90.219`μs`|93.053`μs` `3.14%`|90.534`μs` `0.35%`|
| 311 |bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'numpy.int8'>)|1.640`μs`|1.691`μs` `3.14%`|1.663`μs` `1.40%`|
| 312 |bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'bool'>)|3.364`μs`|3.367`μs` `0.10%`|3.469`μs` `3.13%`|
| 313 |bench_ma.Indexing.time_0d(True, 1, 1000)|16.705`μs`|16.736`μs` `0.19%`|17.227`μs` `3.13%`|
| 314 |bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'numpy.int32'>)|62.795`μs`|64.745`μs` `3.11%`|64.643`μs` `2.94%`|
| 315 |bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'numpy.int64'>)|6.207`μs`|6.400`μs` `3.11%`|6.213`μs` `0.10%`|
| 316 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 4, 'd')|1.294`ms`|1.303`ms` `0.71%`|1.334`ms` `3.10%`|
| 317 |bench_function_base.Sort.time_sort('merge', 'int16', ('sorted_block', 10))|35.018`μs`|35.757`μs` `2.11%`|36.102`μs` `3.10%`|
| 318 |bench_lib.Nan.time_nanmean(200, 2.0)|78.685`μs`|79.074`μs` `0.49%`|81.119`μs` `3.09%`|
| 319 |bench_core.Core.time_eye_100|54.421`μs`|56.083`μs` `3.06%`|54.998`μs` `1.06%`|
| 320 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 2, 'd')|698.701`μs`|719.976`μs` `3.04%`|701.757`μs` `0.44%`|
| 321 |bench_lib.Nan.time_nanmean(200, 0)|78.667`μs`|79.489`μs` `1.05%`|81.062`μs` `3.04%`|
| 322 |bench_linalg.Einsum.time_einsum_multiply(<class 'numpy.float32'>)|117.444`μs`|121.018`μs` `3.04%`|119.166`μs` `1.47%`|
| 323 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 1, 'f')|95.365`μs`|97.679`μs` `2.43%`|98.260`μs` `3.04%`|
| 324 |bench_lib.Nan.time_nanmin(200, 50.0)|22.595`μs`|23.002`μs` `1.80%`|23.277`μs` `3.02%`|
| 325 |bench_linalg.Einsum.time_einsum_noncon_sum_mul2(<class 'numpy.float32'>)|61.602`μs`|62.491`μs` `1.44%`|63.460`μs` `3.02%`|
| 326 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 1, 'f')|141.526`μs`|142.248`μs` `0.51%`|145.762`μs` `2.99%`|
| 327 |bench_reduce.AddReduceSeparate.time_reduce(0, 'complex128')|1.317`ms`|1.356`ms` `2.99%`|1.324`ms` `0.52%`|
| 328 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 2, 'd')|74.231`μs`|76.277`μs` `2.76%`|76.449`μs` `2.99%`|
| 329 |bench_lib.Nan.time_nanvar(200000, 50.0)|4.022`ms`|4.079`ms` `1.41%`|4.142`ms` `2.98%`|
| 330 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 1, 'd')|1.491`ms`|1.513`ms` `1.46%`|1.535`ms` `2.95%`|
| 331 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 4, 'f')|349.159`μs`|359.458`μs` `2.95%`|352.822`μs` `1.05%`|
| 332 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 4, 'd')|93.167`μs`|95.886`μs` `2.92%`|93.918`μs` `0.81%`|
| 333 |bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'bool'>)|36.080`μs`|37.129`μs` `2.91%`|36.332`μs` `0.70%`|
| 334 |bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'numpy.int64'>)|1.744`μs`|1.794`μs` `2.91%`|1.752`μs` `0.46%`|
| 335 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 2, 'f')|142.743`μs`|146.892`μs` `2.91%`|145.681`μs` `2.06%`|
| 336 |bench_ufunc_strides.AVX_ldexp.time_ufunc('d', 2)|57.140`μs`|58.798`μs` `2.90%`|57.634`μs` `0.86%`|
| 337 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint32'>, 1024])|275.954`μs`|277.503`μs` `0.56%`|283.953`μs` `2.90%`|
| 338 |bench_random.RNG.time_normal_zig('MT19937')|1.357`ms`|1.396`ms` `2.89%`|1.380`ms` `1.71%`|
| 339 |bench_shape_base.Block.time_block_simple_row_wise(10)|31.879`μs`|32.359`μs` `1.50%`|32.793`μs` `2.86%`|
| 340 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 1, 'd')|687.683`μs`|707.350`μs` `2.86%`|695.694`μs` `1.16%`|
| 341 |bench_io.LoadtxtUseColsCSV.time_loadtxt_usecols_csv(2)|1.337`ms`|1.348`ms` `0.77%`|1.375`ms` `2.85%`|
| 342 |bench_linalg.Einsum.time_einsum_mul(<class 'numpy.float64'>)|2.142`ms`|2.202`ms` `2.81%`|2.171`ms` `1.36%`|
| 343 |bench_ma.UFunc.time_scalar_1d(False, False, 1000)|53.780`μs`|53.990`μs` `0.39%`|55.286`μs` `2.80%`|
| 344 |bench_scalar.ScalarMath.time_addition('complex64')|911.766`ns`|925.720`ns` `1.53%`|937.036`ns` `2.77%`|
| 345 |bench_import.Import.time_random|116.835`ms`|118.202`ms` `1.17%`|120.066`ms` `2.77%`|
| 346 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 1, 'f')|21.589`μs`|21.797`μs` `0.97%`|22.182`μs` `2.75%`|
| 347 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 2, 'd')|1.269`ms`|1.269`ms` `0.03%`|1.304`ms` `2.75%`|
| 348 |bench_linalg.Lstsq.time_numpy_linalg_lstsq_a__b_float64|1.964`ms`|1.991`ms` `1.37%`|2.018`ms` `2.74%`|
| 349 |bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'numpy.int16'>)|161.782`μs`|163.840`μs` `1.27%`|166.219`μs` `2.74%`|
| 350 |bench_core.Core.time_empty_100|1.167`μs`|1.199`μs` `2.74%`|1.189`μs` `1.92%`|
| 351 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype(5)|2.926`μs`|3.006`μs` `2.73%`|2.970`μs` `1.49%`|
| 352 |bench_ma.UFunc.time_1d(True, True, 100)|54.917`μs`|56.029`μs` `2.02%`|56.413`μs` `2.72%`|
| 353 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 2, 'f')|59.956`μs`|60.924`μs` `1.62%`|61.575`μs` `2.70%`|
| 354 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'numpy.int16'>)|2.709`ms`|2.782`ms` `2.69%`|2.718`ms` `0.33%`|
| 355 |bench_core.Core.time_array_empty|2.304`μs`|2.366`μs` `2.69%`|2.327`μs` `1.01%`|
| 356 |bench_ma.UFunc.time_scalar(True, False, 1000)|36.034`μs`|36.282`μs` `0.69%`|36.988`μs` `2.65%`|
| 357 |bench_array_coercion.ArrayCoercionSmall.time_array_no_copy([1])|4.348`μs`|4.381`μs` `0.77%`|4.463`μs` `2.64%`|
| 358 |bench_ma.Concatenate.time_it('ndarray', 2)|64.045`μs`|65.016`μs` `1.52%`|65.731`μs` `2.63%`|
| 359 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'object'>)|1.315`ms`|1.349`ms` `2.57%`|1.325`ms` `0.77%`|
| 360 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 1, 'D')|25.677`μs`|26.336`μs` `2.57%`|26.010`μs` `1.30%`|
| 361 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 4, 'F')|28.571`μs`|29.034`μs` `1.62%`|29.305`μs` `2.57%`|
| 362 |bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'object'>)|31.458`μs`|31.702`μs` `0.78%`|32.264`μs` `2.56%`|
| 363 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('complex128', 10000)|2.957`ms`|3.033`ms` `2.56%`|2.960`ms` `0.08%`|
| 364 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 4, 'f')|1.784`ms`|1.830`ms` `2.55%`|1.797`ms` `0.72%`|
| 365 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 2, 'f')|144.270`μs`|147.917`μs` `2.53%`|144.649`μs` `0.26%`|
| 366 |bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'numpy.int64'>)|2.043`ms`|2.095`ms` `2.52%`|2.078`ms` `1.72%`|
| 367 |bench_scalar.ScalarMath.time_multiplication('int16')|918.585`ns`|941.648`ns` `2.51%`|931.740`ns` `1.43%`|
| 368 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 1, 'd')|157.206`μs`|161.132`μs` `2.50%`|157.279`μs` `0.05%`|
| 369 |bench_core.Core.time_dstack_l|26.669`μs`|27.335`μs` `2.50%`|26.825`μs` `0.58%`|
| 370 |bench_import.Import.time_matlib|117.530`ms`|119.261`ms` `1.47%`|120.441`ms` `2.48%`|
| 371 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint64'>, 1024])|1.590`ms`|1.615`ms` `1.58%`|1.629`ms` `2.47%`|
| 372 |bench_indexing.ScalarIndexing.time_assign(2)|36.474`μs`|36.782`μs` `0.84%`|37.373`μs` `2.46%`|
| 373 |bench_reduce.AddReduce.time_axis_0|24.024`ms`|24.103`ms` `0.33%`|24.616`ms` `2.46%`|
| 374 |bench_ma.UFunc.time_scalar_1d(False, False, 10)|49.680`μs`|49.987`μs` `0.62%`|50.901`μs` `2.46%`|
| 375 |bench_io.CopyTo.time_copyto_dense|6.779`μs`|6.946`μs` `2.45%`|6.930`μs` `2.22%`|
| 376 |bench_io.LoadtxtCSVComments.time_comment_loadtxt_csv(100)|41.803`μs`|41.991`μs` `0.45%`|42.821`μs` `2.44%`|
| 377 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 1, 'f')|52.229`μs`|53.149`μs` `1.76%`|53.501`μs` `2.43%`|
| 378 |bench_function_base.Sort.time_argsort('quick', 'int16', ('uniform',))|67.476`μs`|69.116`μs` `2.43%`|67.902`μs` `0.63%`|
| 379 |bench_function_base.Sort.time_sort('heap', 'int16', ('reversed',))|398.541`μs`|399.927`μs` `0.35%`|408.196`μs` `2.42%`|
| 380 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'numpy.int16'>)|19.819`μs`|20.292`μs` `2.38%`|20.011`μs` `0.96%`|
| 381 |bench_io.LoadtxtCSVComments.time_comment_loadtxt_csv(100000)|29.615`ms`|30.065`ms` `1.52%`|30.319`ms` `2.38%`|
| 382 |bench_reduce.AddReduceSeparate.time_reduce(1, 'complex256')|2.359`ms`|2.415`ms` `2.36%`|2.398`ms` `1.66%`|
| 383 |bench_core.VarComplex.time_var(1000)|96.090`μs`|98.337`μs` `2.34%`|97.842`μs` `1.82%`|
| 384 |bench_function_base.Sort.time_argsort('heap', 'int64', ('reversed',))|466.108`μs`|472.026`μs` `1.27%`|476.917`μs` `2.32%`|
| 385 |bench_reduce.AddReduceSeparate.time_reduce(1, 'int64')|660.212`μs`|674.040`μs` `2.09%`|675.506`μs` `2.32%`|
| 386 |bench_shape_base.Block2D.time_block2d((16, 16), 'uint64', (4, 4))|128.120`μs`|128.288`μs` `0.13%`|131.084`μs` `2.31%`|
| 387 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 1, 'f')|53.668`μs`|54.901`μs` `2.30%`|54.465`μs` `1.48%`|
| 388 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 2, 'd')|76.773`μs`|77.105`μs` `0.43%`|78.525`μs` `2.28%`|
| 389 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 4, 'f')|48.462`μs`|48.904`μs` `0.91%`|49.568`μs` `2.28%`|
| 390 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'int32')|10.287`μs`|10.513`μs` `2.21%`|10.520`μs` `2.26%`|
| 391 |bench_itemselection.PutMask.time_sparse(False, 'int32')|3.725`μs`|3.809`μs` `2.25%`|3.786`μs` `1.63%`|
| 392 |bench_scalar.ScalarMath.time_addition_pyint('int32')|10.478`μs`|10.608`μs` `1.24%`|10.714`μs` `2.25%`|
| 393 |bench_scalar.ScalarMath.time_addition_pyint('float64')|7.491`μs`|7.660`μs` `2.25%`|7.522`μs` `0.40%`|
| 394 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 4, 'd')|1.298`ms`|1.328`ms` `2.25%`|1.302`ms` `0.28%`|
| 395 |bench_lib.Nan.time_nanstd(200, 90.0)|164.692`μs`|166.090`μs` `0.85%`|168.390`μs` `2.25%`|
| 396 |bench_ma.Indexing.time_1d(True, 1, 10)|16.442`μs`|16.479`μs` `0.22%`|16.810`μs` `2.24%`|
| 397 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'object'>)|45.530`μs`|46.526`μs` `2.19%`|46.544`μs` `2.23%`|
| 398 |bench_core.CorrConv.time_correlate(100000, 100, 'valid')|8.894`ms`|9.091`ms` `2.22%`|8.898`ms` `0.04%`|
| 399 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 2, 'd')|504.247`μs`|512.755`μs` `1.69%`|515.437`μs` `2.22%`|
| 400 |bench_ma.UFunc.time_scalar(False, True, 1000)|35.980`μs`|36.014`μs` `0.09%`|36.777`μs` `2.22%`|
| 401 |bench_reduce.ArgMax.time_argmax(<class 'numpy.float32'>)|198.938`μs`|199.719`μs` `0.39%`|203.342`μs` `2.21%`|
| 402 |bench_shape_base.Block.time_3d(1, 'block')|95.645`μs`|97.763`μs` `2.21%`|97.081`μs` `1.50%`|
| 403 |bench_lib.Nan.time_nancumsum(200000, 2.0)|1.632`ms`|1.668`ms` `2.20%`|1.633`ms` `0.06%`|
| 404 |bench_linalg.Linalg.time_op('norm', 'float64')|83.425`μs`|85.215`μs` `2.15%`|85.257`μs` `2.20%`|
| 405 |bench_linalg.Einsum.time_einsum_noncon_contig_outstride0(<class 'numpy.float32'>)|38.246`μs`|38.654`μs` `1.07%`|39.086`μs` `2.20%`|
| 406 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 1, 'd')|37.693`μs`|38.261`μs` `1.50%`|38.521`μs` `2.20%`|
| 407 |bench_linalg.Eindot.time_dot_trans_at_a|25.360`ms`|25.432`ms` `0.28%`|25.916`ms` `2.19%`|
| 408 |bench_ma.Indexing.time_0d(False, 1, 10)|15.337`μs`|15.448`μs` `0.73%`|15.673`μs` `2.19%`|
| 409 |bench_function_base.Sort.time_sort('merge', 'float64', ('ordered',))|16.072`μs`|16.272`μs` `1.25%`|16.423`μs` `2.19%`|
| 410 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 2, 'f')|1.214`ms`|1.227`ms` `1.06%`|1.241`ms` `2.18%`|
| 411 |bench_function_base.Sort.time_sort('quick', 'int64', ('reversed',))|81.325`μs`|81.493`μs` `0.21%`|83.093`μs` `2.17%`|
| 412 |bench_import.Import.time_numpy_inspect|118.146`ms`|120.696`ms` `2.16%`|118.211`ms` `0.05%`|
| 413 |bench_scalar.ScalarMath.time_multiplication('float16')|1.018`μs`|1.040`μs` `2.16%`|1.040`μs` `2.14%`|
| 414 |bench_lib.Nan.time_nanprod(200, 0.1)|34.864`μs`|35.602`μs` `2.12%`|35.611`μs` `2.14%`|
| 415 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'int16')|5.334`μs`|5.448`μs` `2.14%`|5.362`μs` `0.52%`|
| 416 |bench_lib.Nan.time_nanmean(200000, 2.0)|1.482`ms`|1.514`ms` `2.12%`|1.510`ms` `1.91%`|
| 417 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 1, 'f')|1.697`ms`|1.700`ms` `0.16%`|1.733`ms` `2.11%`|
| 418 |bench_lib.Nan.time_nanargmin(200, 0.1)|52.501`μs`|53.306`μs` `1.53%`|53.610`μs` `2.11%`|
| 419 |bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs([1])|4.962`μs`|5.067`μs` `2.10%`|5.044`μs` `1.65%`|
| 420 |bench_scalar.ScalarMath.time_addition('float16')|1.019`μs`|1.021`μs` `0.27%`|1.040`μs` `2.09%`|
| 421 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 4, 'f')|452.601`μs`|454.171`μs` `0.35%`|462.046`μs` `2.09%`|
| 422 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 2, 'd')|168.360`μs`|169.791`μs` `0.85%`|171.860`μs` `2.08%`|
| 423 |bench_ma.UFunc.time_scalar_1d(False, True, 1000)|90.320`μs`|91.434`μs` `1.23%`|92.191`μs` `2.07%`|
| 424 |bench_scalar.ScalarMath.time_multiplication('int64')|911.303`ns`|913.847`ns` `0.28%`|930.087`ns` `2.06%`|
| 425 |bench_ma.Indexing.time_1d(False, 2, 10)|15.354`μs`|15.466`μs` `0.73%`|15.670`μs` `2.06%`|
| 426 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float64', 10000)|2.829`ms`|2.842`ms` `0.47%`|2.887`ms` `2.05%`|
| 427 |bench_reduce.SmallReduction.time_small|9.369`μs`|9.561`μs` `2.05%`|9.504`μs` `1.44%`|
| 428 |bench_itemselection.PutMask.time_sparse(False, 'float64')|3.972`μs`|4.053`μs` `2.05%`|3.990`μs` `0.47%`|
| 429 |bench_io.Copy.time_memcpy('complex128')|17.094`μs`|17.443`μs` `2.05%`|17.311`μs` `1.27%`|
| 430 |bench_lib.Nan.time_nanmax(200000, 50.0)|100.051`μs`|102.096`μs` `2.04%`|101.432`μs` `1.38%`|
| 431 |bench_core.Core.time_identity_100|57.408`μs`|58.574`μs` `2.03%`|58.318`μs` `1.58%`|
| 432 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 2, 'd')|2.741`ms`|2.796`ms` `2.02%`|2.748`ms` `0.26%`|
| 433 |bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs(5)|3.412`μs`|3.425`μs` `0.40%`|3.480`μs` `2.02%`|
| 434 |bench_ma.UFunc.time_2d(False, False, 10)|39.092`μs`|39.860`μs` `1.96%`|39.880`μs` `2.01%`|
| 435 |bench_lib.Nan.time_nanstd(200, 0.1)|164.339`μs`|165.916`μs` `0.96%`|167.619`μs` `2.00%`|
| 436 |bench_core.CorrConv.time_convolve(1000, 10000, 'full')|10.338`ms`|10.543`ms` `1.98%`|10.391`ms` `0.51%`|
| 437 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 4, 'd')|127.266`μs`|129.780`μs` `1.97%`|127.871`μs` `0.48%`|
| 438 |bench_scalar.ScalarMath.time_addition('int16')|920.797`ns`|930.214`ns` `1.02%`|938.868`ns` `1.96%`|
| 439 |bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'bool'>)|14.678`μs`|14.839`μs` `1.10%`|14.964`μs` `1.95%`|
| 440 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 4, 'f')|58.464`μs`|59.588`μs` `1.92%`|58.517`μs` `0.09%`|
| 441 |bench_function_base.Sort.time_sort('merge', 'int16', ('sorted_block', 1000))|38.219`μs`|38.559`μs` `0.89%`|38.954`μs` `1.92%`|
| 442 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 1, 'f')|137.603`μs`|140.248`μs` `1.92%`|139.464`μs` `1.35%`|
| 443 |bench_linalg.Einsum.time_einsum_sum_mul2(<class 'numpy.float64'>)|61.087`μs`|62.141`μs` `1.73%`|62.239`μs` `1.89%`|
| 444 |bench_ma.UFunc.time_scalar_1d(True, True, 100)|61.384`μs`|61.419`μs` `0.06%`|62.533`μs` `1.87%`|
| 445 |bench_function_base.Median.time_odd|104.201`μs`|104.309`μs` `0.10%`|106.151`μs` `1.87%`|
| 446 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 2, 'f')|60.731`μs`|61.866`μs` `1.87%`|60.853`μs` `0.20%`|
| 447 |bench_lib.Nan.time_nanvar(200, 0)|158.488`μs`|159.724`μs` `0.78%`|161.448`μs` `1.87%`|
| 448 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 4, 'f')|146.259`μs`|148.090`μs` `1.25%`|148.988`μs` `1.87%`|
| 449 |bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'numpy.int64'>)|19.196`μs`|19.554`μs` `1.86%`|19.416`μs` `1.14%`|
| 450 |bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'numpy.int16'>)|4.316`μs`|4.396`μs` `1.85%`|4.394`μs` `1.81%`|
| 451 |bench_linalg.Einsum.time_einsum_sum_mul2(<class 'numpy.float32'>)|59.682`μs`|60.415`μs` `1.23%`|60.778`μs` `1.84%`|
| 452 |bench_function_base.Sort.time_argsort('quick', 'float64', ('ordered',))|75.503`μs`|75.694`μs` `0.25%`|76.879`μs` `1.82%`|
| 453 |bench_function_base.Median.time_wide|4.027`ms`|4.098`ms` `1.77%`|4.100`ms` `1.82%`|
| 454 |bench_reduce.AnyAll.time_all_fast|5.766`μs`|5.870`μs` `1.81%`|5.768`μs` `0.04%`|
| 455 |bench_ma.UFunc.time_2d(True, True, 10)|61.408`μs`|61.882`μs` `0.77%`|62.509`μs` `1.79%`|
| 456 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'numpy.int8'>)|19.784`μs`|19.839`μs` `0.28%`|20.139`μs` `1.79%`|
| 457 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 2, 'f')|41.321`μs`|42.060`μs` `1.79%`|41.564`μs` `0.59%`|
| 458 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 2, 'f')|1.755`ms`|1.786`ms` `1.78%`|1.765`ms` `0.58%`|
| 459 |bench_linalg.Linalg.time_op('norm', 'float32')|61.828`μs`|62.053`μs` `0.36%`|62.927`μs` `1.78%`|
| 460 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 4, 'f')|76.458`μs`|77.808`μs` `1.77%`|76.620`μs` `0.21%`|
| 461 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 1, 'd')|87.923`μs`|88.278`μs` `0.40%`|89.468`μs` `1.76%`|
| 462 |bench_ma.UFunc.time_2d(True, False, 100)|127.479`μs`|128.405`μs` `0.73%`|129.716`μs` `1.76%`|
| 463 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 2, 'd')|1.038`ms`|1.056`ms` `1.75%`|1.047`ms` `0.88%`|
| 464 |bench_lib.Nan.time_nanquantile(200000, 2.0)|3.206`ms`|3.262`ms` `1.75%`|3.228`ms` `0.71%`|
| 465 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 1, 'f')|573.248`μs`|576.811`μs` `0.62%`|583.242`μs` `1.74%`|
| 466 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint8'>, 95])|1.000`ms`|1.017`ms` `1.74%`|1.002`ms` `0.17%`|
| 467 |bench_import.Import.time_ma|117.421`ms`|118.167`ms` `0.64%`|119.458`ms` `1.74%`|
| 468 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'numpy.int64'>)|2.042`ms`|2.056`ms` `0.68%`|2.077`ms` `1.72%`|
| 469 |bench_random.Randint_dtype.time_randint_slow('bool')|145.003`μs`|146.035`μs` `0.71%`|147.487`μs` `1.71%`|
| 470 |bench_shape_base.Block2D.time_block2d((32, 32), 'uint8', (2, 2))|48.475`μs`|48.873`μs` `0.82%`|49.303`μs` `1.71%`|
| 471 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 1, 'd')|63.464`μs`|64.540`μs` `1.69%`|63.935`μs` `0.74%`|
| 472 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 1, 'd')|470.680`μs`|478.635`μs` `1.69%`|472.700`μs` `0.43%`|
| 473 |bench_overrides.ArrayFunction.time_mock_concatenate_numpy|1.013`μs`|1.014`μs` `0.09%`|1.030`μs` `1.69%`|
| 474 |bench_reduce.AddReduceSeparate.time_reduce(1, 'float16')|3.825`ms`|3.829`ms` `0.10%`|3.890`ms` `1.69%`|
| 475 |bench_lib.Nan.time_nanpercentile(200, 0)|280.069`μs`|280.868`μs` `0.28%`|284.772`μs` `1.68%`|
| 476 |bench_scalar.ScalarMath.time_multiplication('int32')|929.517`ns`|945.072`ns` `1.67%`|931.659`ns` `0.23%`|
| 477 |bench_ma.UFunc.time_scalar_1d(True, False, 10)|67.610`μs`|68.310`μs` `1.04%`|68.732`μs` `1.66%`|
| 478 |bench_scalar.ScalarMath.time_addition_pyint('complex64')|13.458`μs`|13.681`μs` `1.66%`|13.564`μs` `0.78%`|
| 479 |bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray(1)|1.365`μs`|1.388`μs` `1.65%`|1.366`μs` `0.03%`|
| 480 |bench_core.PackBits.time_packbits_axis0(<class 'bool'>)|569.319`μs`|572.728`μs` `0.60%`|578.644`μs` `1.64%`|
| 481 |bench_scalar.ScalarMath.time_multiplication('longfloat')|1.010`μs`|1.026`μs` `1.63%`|1.011`μs` `0.07%`|
| 482 |bench_function_base.Sort.time_argsort('heap', 'int16', ('uniform',))|40.030`μs`|40.681`μs` `1.62%`|40.273`μs` `0.61%`|
| 483 |bench_ma.UFunc.time_2d(True, True, 100)|128.602`μs`|130.682`μs` `1.62%`|130.489`μs` `1.47%`|
| 484 |bench_ma.UFunc.time_1d(False, True, 100)|64.575`μs`|65.615`μs` `1.61%`|65.366`μs` `1.23%`|
| 485 |bench_shape_base.Block2D.time_block2d((32, 32), 'uint16', (2, 2))|53.056`μs`|53.728`μs` `1.27%`|53.907`μs` `1.60%`|
| 486 |bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'numpy.int16'>)|18.184`μs`|18.476`μs` `1.60%`|18.248`μs` `0.35%`|
| 487 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'numpy.int16'>)|72.935`μs`|74.101`μs` `1.60%`|74.035`μs` `1.51%`|
| 488 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 1, 'd')|1.860`ms`|1.890`ms` `1.60%`|1.886`ms` `1.37%`|
| 489 |bench_ma.UFunc.time_2d(False, True, 100)|58.558`μs`|59.480`μs` `1.57%`|59.122`μs` `0.96%`|
| 490 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 2, 'd')|76.875`μs`|78.085`μs` `1.57%`|77.597`μs` `0.94%`|
| 491 |bench_ma.UFunc.time_scalar(True, False, 10)|35.978`μs`|36.181`μs` `0.56%`|36.545`μs` `1.57%`|
| 492 |bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'bool'>)|139.416`μs`|141.596`μs` `1.56%`|140.501`μs` `0.78%`|
| 493 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 4, 'd')|509.966`μs`|517.940`μs` `1.56%`|512.070`μs` `0.41%`|
| 494 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 2, 'd')|66.562`μs`|67.596`μs` `1.55%`|67.176`μs` `0.92%`|
| 495 |bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'numpy.int8'>)|2.567`ms`|2.581`ms` `0.56%`|2.606`ms` `1.54%`|
| 496 |bench_scalar.ScalarMath.time_multiplication('complex64')|907.898`ns`|912.936`ns` `0.55%`|921.842`ns` `1.54%`|
| 497 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 4, 'd')|850.818`μs`|863.865`μs` `1.53%`|853.365`μs` `0.30%`|
| 498 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 2, 'd')|98.349`μs`|99.281`μs` `0.95%`|99.849`μs` `1.53%`|
| 499 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 4, 'd')|190.379`μs`|192.885`μs` `1.32%`|193.277`μs` `1.52%`|
| 500 |bench_shape_base.Block2D.time_block2d((128, 128), 'uint8', (4, 4))|165.632`μs`|168.153`μs` `1.52%`|167.502`μs` `1.13%`|
| 501 |bench_function_base.Sort.time_sort('quick', 'int64', ('sorted_block', 1000))|262.629`μs`|266.608`μs` `1.52%`|264.352`μs` `0.66%`|
| 502 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 2, 'f')|1.117`ms`|1.127`ms` `0.94%`|1.134`ms` `1.51%`|
| 503 |bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'numpy.int64'>)|1.695`μs`|1.721`μs` `1.50%`|1.715`μs` `1.13%`|
| 504 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 1, 'd')|2.620`ms`|2.659`ms` `1.49%`|2.650`ms` `1.14%`|
| 505 |bench_lib.Nan.time_nanargmin(200, 90.0)|53.584`μs`|54.379`μs` `1.48%`|54.159`μs` `1.07%`|
| 506 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 4, 'd')|107.158`μs`|108.737`μs` `1.47%`|107.876`μs` `0.67%`|
| 507 |bench_shape_base.Block2D.time_block2d((32, 32), 'uint8', (4, 4))|122.557`μs`|124.363`μs` `1.47%`|124.233`μs` `1.37%`|
| 508 |bench_linalg.Eindot.time_matmul_trans_at_a|26.259`ms`|26.641`ms` `1.45%`|26.373`ms` `0.43%`|
| 509 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 2, 'f')|2.000`ms`|2.029`ms` `1.44%`|2.029`ms` `1.42%`|
| 510 |bench_linalg.Eindot.time_matmul_trans_a_at|9.163`ms`|9.294`ms` `1.43%`|9.239`ms` `0.83%`|
| 511 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'numpy.int64'>)|19.646`μs`|19.710`μs` `0.32%`|19.927`μs` `1.43%`|
| 512 |bench_random.Random.time_rng('binomial 10 0.5')|411.700`μs`|413.462`μs` `0.43%`|417.578`μs` `1.43%`|
| 513 |bench_io.Copy.time_strided_copy('int16')|11.599`μs`|11.690`μs` `0.78%`|11.764`μs` `1.42%`|
| 514 |bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'numpy.int32'>)|20.035`μs`|20.076`μs` `0.21%`|20.314`μs` `1.39%`|
| 515 |bench_lib.Unique.time_unique(200, 0)|31.223`μs`|31.229`μs` `0.02%`|31.656`μs` `1.39%`|
| 516 |bench_shape_base.Block2D.time_block2d((16, 16), 'uint16', (4, 4))|118.909`μs`|120.305`μs` `1.17%`|120.523`μs` `1.36%`|
| 517 |bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'bool'>)|14.413`μs`|14.510`μs` `0.67%`|14.609`μs` `1.36%`|
| 518 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint8'>, 95])|939.018`μs`|951.691`μs` `1.35%`|949.418`μs` `1.11%`|
| 519 |bench_indexing.IndexingStructured0D.time_array_all|1.634`μs`|1.635`μs` `0.05%`|1.656`μs` `1.34%`|
| 520 |bench_records.Records.time_fromarrays_wo_dtype|105.682`ms`|106.868`ms` `1.12%`|107.077`ms` `1.32%`|
| 521 |bench_linalg.Linalg.time_op('norm', 'int32')|83.339`μs`|83.884`μs` `0.65%`|84.437`μs` `1.32%`|
| 522 |bench_ma.UFunc.time_1d(True, True, 10)|54.360`μs`|54.582`μs` `0.41%`|55.075`μs` `1.32%`|
| 523 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 1, 'd')|1.144`ms`|1.159`ms` `1.31%`|1.154`ms` `0.90%`|
| 524 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 4, 'f')|611.579`μs`|617.311`μs` `0.94%`|619.534`μs` `1.30%`|
| 525 |bench_scalar.ScalarMath.time_addition('float32')|916.764`ns`|920.635`ns` `0.42%`|928.522`ns` `1.28%`|
| 526 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 4, 'f')|2.223`ms`|2.242`ms` `0.84%`|2.251`ms` `1.28%`|
| 527 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 2, 'd')|1.051`ms`|1.065`ms` `1.27%`|1.060`ms` `0.81%`|
| 528 |bench_reduce.MinMax.time_max(<class 'numpy.float64'>)|18.540`μs`|18.774`μs` `1.26%`|18.686`μs` `0.79%`|
| 529 |bench_ma.UFunc.time_scalar(True, True, 1000)|21.572`μs`|21.598`μs` `0.12%`|21.840`μs` `1.24%`|
| 530 |bench_scalar.ScalarMath.time_addition('int32')|916.650`ns`|924.980`ns` `0.91%`|927.989`ns` `1.24%`|
| 531 |bench_ufunc.UFunc.time_ufunc_types('spacing')|648.887`μs`|656.819`μs` `1.22%`|649.631`μs` `0.11%`|
| 532 |bench_shape_base.Block2D.time_block2d((16, 16), 'uint32', (2, 2))|48.334`μs`|48.922`μs` `1.22%`|48.661`μs` `0.68%`|
| 533 |bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'str'>)|96.761`ms`|97.920`ms` `1.20%`|97.144`ms` `0.40%`|
| 534 |bench_linalg.Linalg.time_op('norm', 'complex256')|213.533`μs`|216.084`μs` `1.19%`|214.104`μs` `0.27%`|
| 535 |bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'numpy.int8'>)|2.621`μs`|2.647`μs` `0.97%`|2.653`μs` `1.19%`|
| 536 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'numpy.int32'>)|1.518`ms`|1.536`ms` `1.18%`|1.521`ms` `0.15%`|
| 537 |bench_core.PackBits.time_packbits(<class 'bool'>)|3.858`μs`|3.903`μs` `1.18%`|3.870`μs` `0.31%`|
| 538 |bench_linalg.Eindot.time_matmul_d_matmul_b_c|270.096`μs`|270.350`μs` `0.09%`|273.259`μs` `1.17%`|
| 539 |bench_scalar.ScalarMath.time_addition('int64')|912.233`ns`|921.957`ns` `1.07%`|922.877`ns` `1.17%`|
| 540 |bench_scalar.ScalarMath.time_abs('float64')|1.031`μs`|1.043`μs` `1.16%`|1.032`μs` `0.05%`|
| 541 |bench_ma.MA.time_masked_array_l100|54.917`μs`|55.268`μs` `0.64%`|55.551`μs` `1.16%`|
| 542 |bench_function_base.Median.time_tall|3.907`ms`|3.914`ms` `0.16%`|3.952`ms` `1.14%`|
| 543 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int32', 100000)|14.732`ms`|14.812`ms` `0.54%`|14.900`ms` `1.14%`|
| 544 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 1, 'd')|141.256`μs`|142.860`μs` `1.14%`|142.085`μs` `0.59%`|
| 545 |bench_ufunc.UFunc.time_ufunc_types('matmul')|22.647`ms`|22.773`ms` `0.55%`|22.903`ms` `1.13%`|
| 546 |bench_core.PackBits.time_packbits_little(<class 'bool'>)|4.133`μs`|4.135`μs` `0.05%`|4.179`μs` `1.12%`|
| 547 |bench_overrides.ArrayFunction.time_mock_broadcast_to_duck|1.096`μs`|1.106`μs` `0.96%`|1.108`μs` `1.11%`|
| 548 |bench_ma.UFunc.time_scalar(True, False, 100)|36.204`μs`|36.604`μs` `1.11%`|36.328`μs` `0.34%`|
| 549 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 2, 'f')|51.451`μs`|52.019`μs` `1.10%`|51.491`μs` `0.08%`|
| 550 |bench_ma.UFunc.time_scalar(False, True, 100)|36.366`μs`|36.446`μs` `0.22%`|36.767`μs` `1.10%`|
| 551 |bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'str'>)|2.843`ms`|2.852`ms` `0.30%`|2.875`ms` `1.10%`|
| 552 |bench_ufunc.UFunc.time_ufunc_types('logical_or')|564.066`μs`|570.255`μs` `1.10%`|567.450`μs` `0.60%`|
| 553 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 2, 'd')|76.607`μs`|77.444`μs` `1.09%`|76.773`μs` `0.22%`|
| 554 |bench_lib.Nan.time_nanmean(200, 50.0)|79.162`μs`|79.691`μs` `0.67%`|80.012`μs` `1.07%`|
| 555 |bench_function_base.Sort.time_sort('quick', 'int16', ('reversed',))|90.180`μs`|91.140`μs` `1.06%`|90.505`μs` `0.36%`|
| 556 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 4, 'f')|67.127`μs`|67.829`μs` `1.05%`|67.725`μs` `0.89%`|
| 557 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 1, 'd')|2.627`ms`|2.639`ms` `0.46%`|2.654`ms` `1.03%`|
| 558 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 4, 'd')|108.682`μs`|109.789`μs` `1.02%`|108.787`μs` `0.10%`|
| 559 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 1, 'd')|158.702`μs`|159.413`μs` `0.45%`|160.299`μs` `1.01%`|
| 560 |bench_itemselection.PutMask.time_sparse(False, 'float32')|3.698`μs`|3.735`μs` `1.00%`|3.701`μs` `0.06%`|
| 561 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 4, 'f')|140.259`μs`|140.526`μs` `0.19%`|141.657`μs` `1.00%`|
| 562 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'float32')|14.378`μs`|14.450`μs` `0.50%`|14.521`μs` `0.99%`|
| 563 |bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'numpy.int32'>)|1.654`μs`|1.666`μs` `0.77%`|1.670`μs` `0.99%`|
| 564 |bench_array_coercion.ArrayCoercionSmall.time_array_subok(array([5]))|2.567`μs`|2.583`μs` `0.59%`|2.593`μs` `0.99%`|
| 565 |bench_ma.UFunc.time_scalar_1d(True, False, 100)|71.910`μs`|72.310`μs` `0.56%`|72.605`μs` `0.97%`|
| 566 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 4, 'd')|2.008`ms`|2.027`ms` `0.95%`|2.027`ms` `0.94%`|
| 567 |bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'numpy.int32'>)|5.023`μs`|5.071`μs` `0.95%`|5.038`μs` `0.30%`|
| 568 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'complex128')|21.632`μs`|21.807`μs` `0.81%`|21.835`μs` `0.94%`|
| 569 |bench_shape_base.Block.time_block_simple_column_wise(10)|54.886`μs`|55.016`μs` `0.24%`|55.398`μs` `0.93%`|
| 570 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 2, 'f')|1.069`ms`|1.079`ms` `0.93%`|1.075`ms` `0.51%`|
| 571 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 1, 'd')|786.403`μs`|793.686`μs` `0.93%`|789.972`μs` `0.45%`|
| 572 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 1, 'f')|89.319`μs`|90.138`μs` `0.92%`|89.641`μs` `0.36%`|
| 573 |bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'numpy.int8'>)|210.906`μs`|211.424`μs` `0.25%`|212.816`μs` `0.91%`|
| 574 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 2, 'f')|91.166`μs`|91.963`μs` `0.87%`|91.333`μs` `0.18%`|
| 575 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 4, 'f')|66.518`μs`|66.853`μs` `0.50%`|67.088`μs` `0.86%`|
| 576 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 1, 'd')|1.139`ms`|1.149`ms` `0.85%`|1.142`ms` `0.29%`|
| 577 |bench_function_base.Sort.time_sort('quick', 'int16', ('sorted_block', 100))|326.346`μs`|329.124`μs` `0.85%`|328.068`μs` `0.53%`|
| 578 |bench_io.LoadtxtUseColsCSV.time_loadtxt_usecols_csv([1, 3])|1.601`ms`|1.610`ms` `0.57%`|1.614`ms` `0.85%`|
| 579 |bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'numpy.int32'>)|19.301`μs`|19.458`μs` `0.82%`|19.463`μs` `0.84%`|
| 580 |bench_function_base.Sort.time_argsort('merge', 'float64', ('sorted_block', 1000))|62.905`μs`|63.018`μs` `0.18%`|63.432`μs` `0.84%`|
| 581 |bench_ufunc.UFunc.time_ufunc_types('arctan2')|2.016`ms`|2.020`ms` `0.16%`|2.033`ms` `0.84%`|
| 582 |bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'numpy.int32'>)|795.424`μs`|796.931`μs` `0.19%`|802.046`μs` `0.83%`|
| 583 |bench_function_base.Sort.time_argsort('heap', 'float64', ('uniform',))|43.750`μs`|44.052`μs` `0.69%`|44.111`μs` `0.83%`|
| 584 |bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'numpy.int64'>)|15.038`μs`|15.162`μs` `0.82%`|15.147`μs` `0.72%`|
| 585 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 4, 'f')|64.103`μs`|64.628`μs` `0.82%`|64.450`μs` `0.54%`|
| 586 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 1, 'f')|847.263`μs`|854.133`μs` `0.81%`|848.931`μs` `0.20%`|
| 587 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 1, 'd')|1.202`ms`|1.205`ms` `0.23%`|1.212`ms` `0.80%`|
| 588 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float64', 100)|40.961`μs`|41.286`μs` `0.80%`|41.117`μs` `0.38%`|
| 589 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 4, 'd')|182.565`μs`|184.016`μs` `0.80%`|183.649`μs` `0.59%`|
| 590 |bench_random.Random.time_rng('uniform')|33.032`μs`|33.215`μs` `0.55%`|33.295`μs` `0.79%`|
| 591 |bench_ma.MA.time_masked_array_l100_t100|77.276`μs`|77.889`μs` `0.79%`|77.504`μs` `0.30%`|
| 592 |bench_io.LoadtxtReadUint64Integers.time_read_uint64_neg_values(10000)|3.226`ms`|3.240`ms` `0.43%`|3.251`ms` `0.79%`|
| 593 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 4, 'd')|108.819`μs`|109.671`μs` `0.78%`|109.081`μs` `0.24%`|
| 594 |bench_function_base.Sort.time_sort('heap', 'float64', ('uniform',))|38.758`μs`|39.061`μs` `0.78%`|39.051`μs` `0.76%`|
| 595 |bench_function_base.Sort.time_sort('merge', 'int16', ('random',))|35.176`μs`|35.449`μs` `0.78%`|35.390`μs` `0.61%`|
| 596 |bench_ufunc.CustomInplace.time_char_or|53.086`μs`|53.496`μs` `0.77%`|53.218`μs` `0.25%`|
| 597 |bench_core.CorrConv.time_convolve(100000, 1000, 'same')|102.685`ms`|102.959`ms` `0.27%`|103.473`ms` `0.77%`|
| 598 |bench_shape_base.Block2D.time_block2d((64, 64), 'uint8', (2, 2))|60.214`μs`|60.625`μs` `0.68%`|60.673`μs` `0.76%`|
| 599 |bench_core.CorrConv.time_correlate(1000, 10000, 'valid')|9.232`ms`|9.247`ms` `0.16%`|9.301`ms` `0.75%`|
| 600 |bench_import.Import.time_fft|117.986`ms`|118.124`ms` `0.12%`|118.867`ms` `0.75%`|
| 601 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 2, 'd')|477.127`μs`|480.570`μs` `0.72%`|478.255`μs` `0.24%`|
| 602 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype(range(0, 3))|5.681`μs`|5.691`μs` `0.17%`|5.721`μs` `0.72%`|
| 603 |bench_function_base.Sort.time_sort('heap', 'int64', ('sorted_block', 100))|645.193`μs`|645.819`μs` `0.10%`|649.756`μs` `0.71%`|
| 604 |bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'numpy.int16'>)|1.678`μs`|1.690`μs` `0.70%`|1.690`μs` `0.67%`|
| 605 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 4, 'f')|2.340`ms`|2.346`ms` `0.25%`|2.357`ms` `0.69%`|
| 606 |bench_core.UnpackBits.time_unpackbits_axis1_little|115.560`μs`|115.590`μs` `0.03%`|116.334`μs` `0.67%`|
| 607 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 2, 'd')|191.937`μs`|192.426`μs` `0.25%`|193.221`μs` `0.67%`|
| 608 |bench_lib.Nan.time_nanquantile(200, 0.1)|269.454`μs`|271.192`μs` `0.65%`|270.128`μs` `0.25%`|
| 609 |bench_lib.Nan.time_nansum(200, 90.0)|35.845`μs`|36.073`μs` `0.64%`|35.979`μs` `0.37%`|
| 610 |bench_ufunc.UFunc.time_ufunc_types('logaddexp')|619.570`μs`|622.756`μs` `0.51%`|623.329`μs` `0.61%`|
| 611 |bench_scalar.ScalarMath.time_addition_pyint('longfloat')|7.310`μs`|7.326`μs` `0.22%`|7.354`μs` `0.59%`|
| 612 |bench_indexing.ScalarIndexing.time_assign(0)|16.791`μs`|16.807`μs` `0.10%`|16.888`μs` `0.58%`|
| 613 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 1, 'f')|35.390`μs`|35.461`μs` `0.20%`|35.589`μs` `0.56%`|
| 614 |bench_indexing.Indexing.time_op('indexes_rand_', 'I', '')|805.880`μs`|810.315`μs` `0.55%`|805.931`μs` `0.01%`|
| 615 |bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs(array([5]))|1.443`μs`|1.450`μs` `0.52%`|1.449`μs` `0.43%`|
| 616 |bench_function_base.Sort.time_sort('quick', 'int64', ('random',))|407.923`μs`|409.984`μs` `0.51%`|409.485`μs` `0.38%`|
| 617 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int32', 100)|27.214`μs`|27.350`μs` `0.50%`|27.269`μs` `0.20%`|
| 618 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('object', 10000)|5.053`ms`|5.078`ms` `0.50%`|5.056`ms` `0.06%`|
| 619 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint64'>, 8)|23.030`μs`|23.144`μs` `0.50%`|23.095`μs` `0.29%`|
| 620 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 4, 'f')|58.047`μs`|58.331`μs` `0.49%`|58.265`μs` `0.38%`|
| 621 |bench_lib.Nan.time_nanvar(200, 90.0)|158.206`μs`|158.944`μs` `0.47%`|158.619`μs` `0.26%`|
| 622 |bench_linalg.Eindot.time_dot_trans_a_at|9.136`ms`|9.145`ms` `0.10%`|9.178`ms` `0.46%`|
| 623 |bench_function_base.Sort.time_sort('merge', 'int16', ('ordered',))|9.710`μs`|9.750`μs` `0.41%`|9.754`μs` `0.46%`|
| 624 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'numpy.int32'>)|78.862`μs`|79.190`μs` `0.42%`|79.208`μs` `0.44%`|
| 625 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float32', 10)|15.266`μs`|15.332`μs` `0.43%`|15.321`μs` `0.36%`|
| 626 |bench_function_base.Sort.time_argsort('merge', 'float64', ('ordered',))|20.013`μs`|20.098`μs` `0.42%`|20.053`μs` `0.20%`|
| 627 |bench_ufunc_strides.AVX_UFunc_log.time_log(2, 'f')|49.099`μs`|49.300`μs` `0.41%`|49.272`μs` `0.35%`|
| 628 |bench_function_base.Select.time_select_larger|627.300`μs`|628.359`μs` `0.17%`|629.859`μs` `0.41%`|
| 629 |bench_itemselection.PutMask.time_dense(True, 'int64')|3.795`μs`|3.810`μs` `0.40%`|3.809`μs` `0.36%`|
| 630 |bench_function_base.Sort.time_argsort('quick', 'int16', ('sorted_block', 100))|389.644`μs`|391.004`μs` `0.35%`|391.041`μs` `0.36%`|
| 631 |bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'str'>)|958.439`μs`|958.736`μs` `0.03%`|961.645`μs` `0.33%`|
| 632 |bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'str'>)|193.120`ms`|193.716`ms` `0.31%`|193.148`ms` `0.01%`|
| 633 |bench_function_base.Sort.time_argsort('quick', 'float64', ('uniform',))|126.156`μs`|126.543`μs` `0.31%`|126.274`μs` `0.09%`|
| 634 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('str', 10)|66.423`μs`|66.478`μs` `0.08%`|66.613`μs` `0.29%`|
| 635 |bench_core.CorrConv.time_convolve(100000, 10, 'full')|263.169`μs`|263.844`μs` `0.26%`|263.490`μs` `0.12%`|
| 636 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 2, 'd')|1.715`ms`|1.719`ms` `0.24%`|1.719`ms` `0.25%`|
| 637 |bench_shape_base.Block2D.time_block2d((16, 16), 'uint16', (2, 2))|45.492`μs`|45.553`μs` `0.13%`|45.599`μs` `0.24%`|
| 638 |bench_linalg.Eindot.time_matmul_trans_a_atc|9.485`ms`|9.505`ms` `0.21%`|9.487`ms` `0.01%`|
| 639 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 1, 'f')|2.244`ms`|2.248`ms` `0.18%`|2.244`ms` `0.02%`|
| 640 |bench_io.LoadtxtCSVSkipRows.time_skiprows_csv(10000)|95.454`ms`|95.574`ms` `0.13%`|95.561`ms` `0.11%`|
| 641 |bench_function_base.Sort.time_argsort('heap', 'int64', ('sorted_block', 1000))|607.817`μs`|608.035`μs` `0.04%`|608.329`μs` `0.08%`|
| 642 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 4, 'f')|2.232`ms`|2.233`ms` `0.07%`|2.233`ms` `0.04%`|
| 643 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 1, 'f')|1.364`ms`|434.724`μs` `-68.13%`|440.224`μs` `-67.73%`|
| 644 |bench_core.CorrConv.time_correlate(100000, 10, 'full')|590.861`μs`|254.708`μs` `-56.89%`|255.383`μs` `-56.78%`|
| 645 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 1, 'f')|2.161`ms`|1.007`ms` `-53.41%`|1.014`ms` `-53.10%`|
| 646 |bench_lib.Nan.time_nanmin(200000, 0.1)|213.893`μs`|101.115`μs` `-52.73%`|101.154`μs` `-52.71%`|
| 647 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 2, 'f')|921.544`μs`|439.704`μs` `-52.29%`|441.564`μs` `-52.08%`|
| 648 |bench_lib.Nan.time_nanmin(200000, 90.0)|210.770`μs`|102.161`μs` `-51.53%`|102.244`μs` `-51.49%`|
| 649 |bench_lib.Nan.time_nanmin(200000, 0)|202.617`μs`|100.631`μs` `-50.33%`|100.802`μs` `-50.25%`|
| 650 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 1, 'd')|1.715`ms`|882.258`μs` `-48.57%`|884.931`μs` `-48.41%`|
| 651 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 1, 'f')|1.998`ms`|1.092`ms` `-45.35%`|1.105`ms` `-44.68%`|
| 652 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 4, 'd')|936.097`μs`|521.437`μs` `-44.30%`|527.222`μs` `-43.68%`|
| 653 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 4, 'f')|2.028`ms`|1.133`ms` `-44.12%`|1.157`ms` `-42.95%`|
| 654 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 1, 'f')|2.995`ms`|1.691`ms` `-43.54%`|2.998`ms` `0.12%`|
| 655 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 4, 'd')|2.192`ms`|1.254`ms` `-42.80%`|1.257`ms` `-42.62%`|
| 656 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 4, 'f')|3.048`ms`|1.760`ms` `-42.27%`|3.099`ms` `1.68%`|
| 657 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 4, 'f')|2.106`ms`|1.256`ms` `-40.34%`|1.283`ms` `-39.05%`|
| 658 |bench_app.LaplaceInplace.time_it('inplace')|561.286`ms`|339.985`ms` `-39.43%`|406.848`ms` `-27.52%`|
| 659 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 4, 'd')|2.944`ms`|1.805`ms` `-38.69%`|3.003`ms` `2.02%`|
| 660 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 2, 'd')|3.048`ms`|2.009`ms` `-34.08%`|2.012`ms` `-33.97%`|
| 661 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 2, 'd')|2.976`ms`|1.987`ms` `-33.24%`|2.010`ms` `-32.47%`|
| 662 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 1, 'f')|131.512`μs`|89.696`μs` `-31.80%`|93.309`μs` `-29.05%`|
| 663 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 1, 'd')|3.793`ms`|2.706`ms` `-28.66%`|2.714`ms` `-28.46%`|
| 664 |bench_core.CorrConv.time_correlate(50, 10000, 'full')|588.057`μs`|439.129`μs` `-25.33%`|439.678`μs` `-25.23%`|
| 665 |bench_ufunc.UFunc.time_ufunc_types('expm1')|10.735`ms`|8.101`ms` `-24.54%`|8.147`ms` `-24.11%`|
| 666 |bench_ufunc.UFunc.time_ufunc_types('cbrt')|2.368`ms`|1.807`ms` `-23.66%`|1.819`ms` `-23.17%`|
| 667 |bench_core.CorrConv.time_convolve(50, 10000, 'same')|535.928`μs`|413.677`μs` `-22.81%`|416.446`μs` `-22.29%`|
| 668 |bench_ufunc.UFunc.time_ufunc_types('log10')|4.576`ms`|3.574`ms` `-21.90%`|3.606`ms` `-21.19%`|
| 669 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint32'>, 2047])|320.470`μs`|265.603`μs` `-17.12%`|283.935`μs` `-11.40%`|
| 670 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint32'>, 1535])|321.935`μs`|267.926`μs` `-16.78%`|289.272`μs` `-10.15%`|
| 671 |bench_ufunc.UFunc.time_ufunc_types('divide')|1.287`ms`|1.079`ms` `-16.13%`|1.100`ms` `-14.48%`|
| 672 |bench_ufunc.UFunc.time_ufunc_types('exp2')|5.799`ms`|4.911`ms` `-15.32%`|4.917`ms` `-15.21%`|
| 673 |bench_ufunc.UFunc.time_ufunc_types('tanh')|6.789`ms`|5.776`ms` `-14.92%`|5.895`ms` `-13.17%`|
| 674 |bench_ufunc.UFunc.time_ufunc_types('float_power')|12.678`ms`|10.786`ms` `-14.92%`|11.016`ms` `-13.11%`|
| 675 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 4, 'd')|269.925`μs`|229.719`μs` `-14.90%`|232.144`μs` `-14.00%`|
| 676 |bench_ufunc.UFunc.time_ufunc_types('sinh')|7.915`ms`|6.830`ms` `-13.71%`|6.835`ms` `-13.65%`|
| 677 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 4, 'f')|172.887`μs`|150.688`μs` `-12.84%`|154.406`μs` `-10.69%`|
| 678 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 4, 'd')|206.709`μs`|180.259`μs` `-12.80%`|193.893`μs` `-6.20%`|
| 679 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 4, 'd')|152.338`μs`|132.900`μs` `-12.76%`|134.765`μs` `-11.54%`|
| 680 |bench_io.Copy.time_memcpy_large_out_of_place('complex64')|4.622`ms`|4.044`ms` `-12.51%`|4.686`ms` `1.37%`|
| 681 |bench_ma.UFunc.time_1d(False, True, 10)|73.223`μs`|64.574`μs` `-11.81%`|65.317`μs` `-10.80%`|
| 682 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint64'>, 2047])|337.784`μs`|298.558`μs` `-11.61%`|330.614`μs` `-2.12%`|
| 683 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 2, 'd')|163.006`μs`|145.064`μs` `-11.01%`|149.612`μs` `-8.22%`|
| 684 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint64'>, 1024])|337.524`μs`|301.614`μs` `-10.64%`|345.744`μs` `2.44%`|
| 685 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 2, 'd')|171.600`μs`|154.427`μs` `-10.01%`|159.577`μs` `-7.01%`|
| 686 |bench_lib.Nan.time_nancumprod(200, 0.1)|33.151`μs`|29.912`μs` `-9.77%`|30.072`μs` `-9.29%`|
| 687 |bench_lib.Nan.time_nanquantile(200000, 0)|2.772`ms`|2.515`ms` `-9.28%`|2.921`ms` `5.37%`|
| 688 |bench_linalg.Einsum.time_einsum_noncon_contig_contig(<class 'numpy.float64'>)|48.975`μs`|44.699`μs` `-8.73%`|45.274`μs` `-7.56%`|
| 689 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint64'>, 95])|844.801`μs`|771.936`μs` `-8.63%`|806.777`μs` `-4.50%`|
| 690 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 2, 'd')|201.319`μs`|184.359`μs` `-8.42%`|186.487`μs` `-7.37%`|
| 691 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 4, 'd')|206.898`μs`|189.541`μs` `-8.39%`|198.736`μs` `-3.94%`|
| 692 |bench_lib.Nan.time_nanmedian(200000, 0)|3.185`ms`|2.921`ms` `-8.32%`|2.969`ms` `-6.79%`|
| 693 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 4, 'f')|158.418`μs`|145.268`μs` `-8.30%`|162.821`μs` `2.78%`|
| 694 |bench_lib.Nan.time_nanquantile(200000, 0.1)|3.199`ms`|2.948`ms` `-7.86%`|3.142`ms` `-1.80%`|
| 695 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'complex128')|31.476`μs`|29.126`μs` `-7.47%`|29.439`μs` `-6.47%`|
| 696 |bench_core.CorrConv.time_convolve(50, 100, 'full')|15.547`μs`|14.418`μs` `-7.27%`|14.542`μs` `-6.47%`|
| 697 |bench_lib.Nan.time_nanpercentile(200000, 0)|3.403`ms`|3.157`ms` `-7.23%`|3.163`ms` `-7.06%`|
| 698 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 2, 'f')|65.468`μs`|60.907`μs` `-6.97%`|61.062`μs` `-6.73%`|
| 699 |bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), subok=True, where=True))|2.677`μs`|2.493`μs` `-6.89%`|2.543`μs` `-5.02%`|
| 700 |bench_ufunc.UFunc.time_ufunc_types('ceil')|509.828`μs`|475.073`μs` `-6.82%`|488.331`μs` `-4.22%`|
| 701 |bench_itemselection.PutMask.time_dense(True, 'float32')|3.923`μs`|3.664`μs` `-6.61%`|3.740`μs` `-4.68%`|
| 702 |bench_lib.Nan.time_nanstd(200000, 2.0)|2.225`ms`|2.078`ms` `-6.59%`|2.186`ms` `-1.72%`|
| 703 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'float64')|20.052`μs`|18.748`μs` `-6.50%`|18.855`μs` `-5.97%`|
| 704 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 1, 'd')|82.238`μs`|76.910`μs` `-6.48%`|78.557`μs` `-4.48%`|
| 705 |bench_core.Core.time_tril_indices_500|1.541`ms`|1.441`ms` `-6.48%`|1.486`ms` `-3.52%`|
| 706 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 2, 'd')|105.074`μs`|98.380`μs` `-6.37%`|99.013`μs` `-5.77%`|
| 707 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint32'>, 1024])|1.606`ms`|1.504`ms` `-6.36%`|1.681`ms` `4.62%`|
| 708 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint16'>, 2047])|291.443`μs`|272.949`μs` `-6.35%`|292.457`μs` `0.35%`|
| 709 |bench_indexing.Indexing.time_op('indexes_', 'I', '=1')|344.456`μs`|322.621`μs` `-6.34%`|330.791`μs` `-3.97%`|
| 710 |bench_io.Copy.time_strided_assign('float32')|6.313`μs`|5.920`μs` `-6.22%`|6.028`μs` `-4.51%`|
| 711 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 1, 'd')|147.312`μs`|138.205`μs` `-6.18%`|142.304`μs` `-3.40%`|
| 712 |bench_ufunc.UFunc.time_ufunc_types('true_divide')|1.135`ms`|1.066`ms` `-6.03%`|1.082`ms` `-4.61%`|
| 713 |bench_ufunc.UFunc.time_ufunc_types('sign')|783.086`μs`|735.936`μs` `-6.02%`|801.400`μs` `2.34%`|
| 714 |bench_itemselection.PutMask.time_dense(True, 'int16')|3.943`μs`|3.711`μs` `-5.90%`|3.725`μs` `-5.55%`|
| 715 |bench_ufunc.Custom.time_or_bool|2.840`μs`|2.674`μs` `-5.83%`|2.784`μs` `-1.97%`|
| 716 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 2, 'd')|160.453`μs`|151.356`μs` `-5.67%`|156.581`μs` `-2.41%`|
| 717 |bench_ma.Concatenate.time_it('unmasked', 2)|48.326`μs`|45.593`μs` `-5.65%`|47.176`μs` `-2.38%`|
| 718 |bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'numpy.int16'>)|85.499`μs`|80.665`μs` `-5.65%`|85.580`μs` `0.09%`|
| 719 |bench_function_base.Sort.time_sort('heap', 'int16', ('uniform',))|30.114`μs`|28.413`μs` `-5.65%`|28.675`μs` `-4.78%`|
| 720 |bench_random.Shuffle.time_100000|1.339`ms`|1.264`ms` `-5.64%`|1.319`ms` `-1.51%`|
| 721 |bench_itemselection.PutMask.time_sparse(True, 'int64')|3.763`μs`|3.551`μs` `-5.63%`|3.558`μs` `-5.45%`|
| 722 |bench_random.RNG.time_32bit('numpy')|324.728`μs`|306.621`μs` `-5.58%`|316.281`μs` `-2.60%`|
| 723 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 4, 'f')|157.177`μs`|148.533`μs` `-5.50%`|166.069`μs` `5.66%`|
| 724 |bench_ufunc.UFunc.time_ufunc_types('equal')|568.353`μs`|537.205`μs` `-5.48%`|550.610`μs` `-3.12%`|
| 725 |bench_lib.Nan.time_nanpercentile(200000, 50.0)|5.411`ms`|5.115`ms` `-5.48%`|5.190`ms` `-4.08%`|
| 726 |bench_core.Indices.time_indices|1.759`ms`|1.664`ms` `-5.39%`|1.687`ms` `-4.06%`|
| 727 |bench_core.PackBits.time_packbits_little(<class 'numpy.uint64'>)|65.557`μs`|62.072`μs` `-5.31%`|62.717`μs` `-4.33%`|
| 728 |bench_io.Copy.time_cont_assign('float64')|6.818`μs`|6.458`μs` `-5.29%`|6.472`μs` `-5.08%`|
| 729 |bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'numpy.int32'>)|444.052`μs`|420.689`μs` `-5.26%`|440.104`μs` `-0.89%`|
| 730 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 4, 'd')|129.334`μs`|122.546`μs` `-5.25%`|125.215`μs` `-3.18%`|
| 731 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint8'>, 64])|735.052`μs`|696.707`μs` `-5.22%`|746.540`μs` `1.56%`|
| 732 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('float64'), 30000)|14.414`ms`|13.665`ms` `-5.20%`|13.851`ms` `-3.91%`|
| 733 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'complex128')|13.999`μs`|13.277`μs` `-5.16%`|13.366`μs` `-4.52%`|
| 734 |bench_shape_base.Block2D.time_block2d((16, 16), 'uint64', (2, 2))|56.045`μs`|53.157`μs` `-5.15%`|53.234`μs` `-5.02%`|
| 735 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 4, 'f')|156.666`μs`|148.652`μs` `-5.12%`|154.426`μs` `-1.43%`|
| 736 |bench_function_base.Sort.time_argsort('quick', 'float64', ('sorted_block', 1000))|360.630`μs`|342.245`μs` `-5.10%`|350.390`μs` `-2.84%`|
| 737 |bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'numpy.int16'>)|2.775`ms`|2.634`ms` `-5.07%`|2.790`ms` `0.53%`|
| 738 |bench_random.RNG.time_normal_zig('PCG64')|1.099`ms`|1.043`ms` `-5.05%`|1.132`ms` `3.04%`|
| 739 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint16'>, 95])|243.212`μs`|230.980`μs` `-5.03%`|279.003`μs` `14.72%`|
| 740 |bench_ma.UFunc.time_scalar_1d(False, False, 100)|52.478`μs`|49.839`μs` `-5.03%`|51.788`μs` `-1.32%`|
| 741 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 4, 'd')|113.478`μs`|107.807`μs` `-5.00%`|109.020`μs` `-3.93%`|
| 742 |bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint64', (2, 2))|2.755`ms`|2.618`ms` `-4.97%`|2.658`ms` `-3.50%`|
| 743 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'longfloat')|13.581`μs`|12.912`μs` `-4.93%`|12.930`μs` `-4.79%`|
| 744 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 4, 'f')|78.348`μs`|74.547`μs` `-4.85%`|76.021`μs` `-2.97%`|
| 745 |bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'numpy.int32'>)|3.188`ms`|3.034`ms` `-4.83%`|3.284`ms` `2.99%`|
| 746 |bench_lib.Nan.time_nancumsum(200, 0.1)|31.783`μs`|30.259`μs` `-4.79%`|31.321`μs` `-1.45%`|
| 747 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 4, 'f')|155.431`μs`|147.987`μs` `-4.79%`|167.476`μs` `7.75%`|
| 748 |bench_lib.Nan.time_nanmax(200000, 2.0)|104.867`μs`|99.883`μs` `-4.75%`|102.229`μs` `-2.52%`|
| 749 |bench_ufunc.UFunc.time_ufunc_types('conjugate')|689.388`μs`|656.787`μs` `-4.73%`|662.212`μs` `-3.94%`|
| 750 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'float16')|7.685`μs`|7.322`μs` `-4.72%`|7.355`μs` `-4.29%`|
| 751 |bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'numpy.int32'>)|1.601`ms`|1.526`ms` `-4.69%`|1.558`ms` `-2.72%`|
| 752 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 1, 'F')|34.344`μs`|32.742`μs` `-4.66%`|33.203`μs` `-3.32%`|
| 753 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'float16')|5.318`μs`|5.071`μs` `-4.65%`|5.814`μs` `9.32%`|
| 754 |bench_ufunc.CustomScalar.time_less_than_scalar2(<class 'numpy.float32'>)|10.127`μs`|9.658`μs` `-4.63%`|9.795`μs` `-3.29%`|
| 755 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 4, 'd')|783.249`μs`|747.974`μs` `-4.50%`|757.538`μs` `-3.28%`|
| 756 |bench_io.Copy.time_memcpy_large_out_of_place('complex128')|7.538`ms`|7.199`ms` `-4.49%`|7.390`ms` `-1.96%`|
| 757 |bench_ma.UFunc.time_scalar_1d(False, True, 100)|81.204`μs`|77.611`μs` `-4.42%`|79.789`μs` `-1.74%`|
| 758 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 1, 'd')|165.047`μs`|157.748`μs` `-4.42%`|160.954`μs` `-2.48%`|
| 759 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 2, 'f')|64.454`μs`|61.608`μs` `-4.42%`|66.277`μs` `2.83%`|
| 760 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 4, 'f')|156.886`μs`|149.976`μs` `-4.40%`|155.295`μs` `-1.01%`|
| 761 |bench_ma.Concatenate.time_it('unmasked', 100)|417.952`μs`|399.619`μs` `-4.39%`|407.304`μs` `-2.55%`|
| 762 |bench_reduce.AddReduceSeparate.time_reduce(1, 'int16')|817.361`μs`|781.650`μs` `-4.37%`|803.079`μs` `-1.75%`|
| 763 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'int64')|19.719`μs`|18.860`μs` `-4.36%`|18.887`μs` `-4.22%`|
| 764 |bench_ufunc.UFunc.time_ufunc_types('fabs')|517.487`μs`|494.982`μs` `-4.35%`|504.164`μs` `-2.57%`|
| 765 |bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'numpy.int64'>)|6.018`ms`|5.758`ms` `-4.31%`|6.235`ms` `3.61%`|
| 766 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('float64'), 300000)|142.545`ms`|136.428`ms` `-4.29%`|138.558`ms` `-2.80%`|
| 767 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'bool'>)|821.208`μs`|786.007`μs` `-4.29%`|825.293`μs` `0.50%`|
| 768 |bench_lib.Nan.time_nanargmax(200, 0.1)|54.929`μs`|52.593`μs` `-4.25%`|53.814`μs` `-2.03%`|
| 769 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'int32')|7.642`μs`|7.319`μs` `-4.23%`|7.383`μs` `-3.39%`|
| 770 |bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'numpy.int64'>)|534.808`μs`|512.391`μs` `-4.19%`|568.892`μs` `6.37%`|
| 771 |bench_scalar.ScalarMath.time_addition('complex256')|1.050`μs`|1.007`μs` `-4.17%`|1.026`μs` `-2.28%`|
| 772 |bench_reduce.AddReduceSeparate.time_reduce(1, 'float32')|259.076`μs`|248.394`μs` `-4.12%`|255.015`μs` `-1.57%`|
| 773 |bench_shape_base.Block.time_block_complicated(100)|1.861`ms`|1.784`ms` `-4.10%`|1.879`ms` `0.98%`|
| 774 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 4, 'f')|79.378`μs`|76.129`μs` `-4.09%`|77.396`μs` `-2.50%`|
| 775 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'numpy.int8'>)|2.572`ms`|2.467`ms` `-4.08%`|2.506`ms` `-2.57%`|
| 776 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'numpy.int32'>)|3.067`ms`|2.943`ms` `-4.04%`|3.278`ms` `6.91%`|
| 777 |bench_ufunc.CustomInplace.time_int_or_temp|320.673`μs`|307.760`μs` `-4.03%`|313.215`μs` `-2.33%`|
| 778 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 4, 'F')|21.129`μs`|20.285`μs` `-3.99%`|21.365`μs` `1.11%`|
| 779 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 2, 'f')|452.838`μs`|434.784`μs` `-3.99%`|441.389`μs` `-2.53%`|
| 780 |bench_ufunc.UFunc.time_ufunc_types('deg2rad')|517.919`μs`|497.368`μs` `-3.97%`|501.505`μs` `-3.17%`|
| 781 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'int32')|9.817`μs`|9.428`μs` `-3.97%`|9.500`μs` `-3.23%`|
| 782 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 4, 'd')|1.032`ms`|991.426`μs` `-3.96%`|1.025`ms` `-0.73%`|
| 783 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 4, 'd')|1.059`ms`|1.018`ms` `-3.96%`|1.073`ms` `1.28%`|
| 784 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('float64'), 3000)|1.425`ms`|1.369`ms` `-3.93%`|1.431`ms` `0.43%`|
| 785 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 1, 'f')|44.003`μs`|42.281`μs` `-3.91%`|46.290`μs` `5.20%`|
| 786 |bench_lib.Nan.time_nanprod(200000, 0)|1.259`ms`|1.210`ms` `-3.90%`|1.216`ms` `-3.43%`|
| 787 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int16'>, 43)|10.370`μs`|9.967`μs` `-3.89%`|10.156`μs` `-2.06%`|
| 788 |bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs(range(0, 3))|6.647`μs`|6.390`μs` `-3.87%`|6.454`μs` `-2.90%`|
| 789 |bench_shape_base.Block2D.time_block2d((256, 256), 'uint8', (4, 4))|228.549`μs`|219.715`μs` `-3.87%`|222.635`μs` `-2.59%`|
| 790 |bench_function_base.Sort.time_argsort('merge', 'int64', ('ordered',))|15.536`μs`|14.939`μs` `-3.84%`|14.986`μs` `-3.54%`|
| 791 |bench_io.CopyTo.time_copyto_sparse|42.950`μs`|41.304`μs` `-3.83%`|41.734`μs` `-2.83%`|
| 792 |bench_ufunc.UFunc.time_ufunc_types('arctanh')|3.961`ms`|3.810`ms` `-3.82%`|3.873`ms` `-2.21%`|
| 793 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint8'>, 43)|11.027`μs`|10.608`μs` `-3.80%`|10.663`μs` `-3.30%`|
| 794 |bench_ufunc.UFunc.time_ufunc_types('not_equal')|576.379`μs`|554.505`μs` `-3.80%`|559.058`μs` `-3.01%`|
| 795 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'numpy.int64'>)|4.194`ms`|4.036`ms` `-3.77%`|4.479`ms` `6.80%`|
| 796 |bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.)))|2.366`μs`|2.277`μs` `-3.77%`|2.331`μs` `-1.48%`|
| 797 |bench_function_base.Sort.time_argsort('merge', 'int16', ('sorted_block', 100))|115.274`μs`|110.934`μs` `-3.77%`|112.761`μs` `-2.18%`|
| 798 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('complex128'), 3000)|2.345`ms`|2.257`ms` `-3.75%`|2.280`ms` `-2.75%`|
| 799 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 4, 'f')|2.141`ms`|2.061`ms` `-3.74%`|2.099`ms` `-1.97%`|
| 800 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 2, 'd')|101.367`μs`|97.639`μs` `-3.68%`|100.174`μs` `-1.18%`|
| 801 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'float16')|10.948`μs`|10.546`μs` `-3.68%`|10.834`μs` `-1.04%`|
| 802 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 1, 'f')|35.175`μs`|33.884`μs` `-3.67%`|34.449`μs` `-2.06%`|
| 803 |bench_array_coercion.ArrayCoercionSmall.time_array([1])|2.824`μs`|2.721`μs` `-3.66%`|2.729`μs` `-3.38%`|
| 804 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 4, 'd')|170.552`μs`|164.316`μs` `-3.66%`|178.150`μs` `4.46%`|
| 805 |bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint64', (4, 4))|3.174`ms`|3.058`ms` `-3.65%`|3.129`ms` `-1.41%`|
| 806 |bench_core.CorrConv.time_correlate(50, 10, 'full')|4.471`μs`|4.309`μs` `-3.64%`|4.523`μs` `1.14%`|
| 807 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 2, 'D')|20.647`μs`|19.899`μs` `-3.62%`|25.235`μs` `22.22%`|
| 808 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 2, 'd')|103.993`μs`|100.247`μs` `-3.60%`|100.715`μs` `-3.15%`|
| 809 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('complex128'), 300000)|234.357`ms`|226.013`ms` `-3.56%`|231.968`ms` `-1.02%`|
| 810 |bench_function_base.Sort.time_argsort('merge', 'int16', ('ordered',))|15.262`μs`|14.720`μs` `-3.55%`|14.763`μs` `-3.27%`|
| 811 |bench_scalar.ScalarMath.time_power_of_two('int16')|56.417`μs`|54.424`μs` `-3.53%`|57.162`μs` `1.32%`|
| 812 |bench_lib.Nan.time_nanprod(200, 0)|35.963`μs`|34.694`μs` `-3.53%`|35.799`μs` `-0.46%`|
| 813 |bench_shape_base.Block.time_block_simple_column_wise(1)|33.362`μs`|32.206`μs` `-3.46%`|32.876`μs` `-1.46%`|
| 814 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'float64')|13.479`μs`|13.014`μs` `-3.45%`|13.106`μs` `-2.77%`|
| 815 |bench_ufunc.Scalar.time_add_scalar_conv_complex|3.372`μs`|3.256`μs` `-3.45%`|3.340`μs` `-0.94%`|
| 816 |bench_core.CorrConv.time_correlate(50, 10, 'valid')|4.400`μs`|4.250`μs` `-3.42%`|4.364`μs` `-0.82%`|
| 817 |bench_shape_base.Block.time_block_simple_column_wise(100)|599.246`μs`|578.811`μs` `-3.41%`|580.447`μs` `-3.14%`|
| 818 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 1, 'f')|499.347`μs`|482.345`μs` `-3.40%`|483.744`μs` `-3.12%`|
| 819 |bench_ufunc.UFunc.time_ufunc_types('rad2deg')|512.464`μs`|495.055`μs` `-3.40%`|504.641`μs` `-1.53%`|
| 820 |bench_core.Core.time_arange_100|1.816`μs`|1.754`μs` `-3.37%`|1.775`μs` `-2.24%`|
| 821 |bench_ufunc.UFunc.time_ufunc_types('minimum')|897.392`μs`|867.466`μs` `-3.33%`|891.463`μs` `-0.66%`|
| 822 |bench_shape_base.Block.time_block_simple_row_wise(100)|321.824`μs`|311.109`μs` `-3.33%`|315.336`μs` `-2.02%`|
| 823 |bench_lib.Nan.time_nansum(200, 0.1)|36.151`μs`|34.948`μs` `-3.33%`|36.198`μs` `0.13%`|
| 824 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 1, 'd')|55.605`μs`|53.759`μs` `-3.32%`|59.095`μs` `6.28%`|
| 825 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 4, 'f')|1.179`ms`|1.140`ms` `-3.28%`|1.174`ms` `-0.42%`|
| 826 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 1, 'd')|86.194`μs`|83.392`μs` `-3.25%`|88.185`μs` `2.31%`|
| 827 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'numpy.int8'>)|3.824`ms`|3.701`ms` `-3.23%`|3.734`ms` `-2.35%`|
| 828 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('bool'), 30000)|123.843`ms`|119.858`ms` `-3.22%`|124.368`ms` `0.42%`|
| 829 |bench_ufunc.CustomScalar.time_add_scalar2(<class 'numpy.float64'>)|17.197`μs`|16.644`μs` `-3.21%`|17.067`μs` `-0.76%`|
| 830 |bench_linalg.Linalg.time_op('norm', 'complex128')|143.284`μs`|138.720`μs` `-3.18%`|141.285`μs` `-1.39%`|
| 831 |bench_shape_base.Block2D.time_block2d((512, 512), 'uint16', (2, 2))|546.649`μs`|529.242`μs` `-3.18%`|542.672`μs` `-0.73%`|
| 832 |bench_shape_base.Block.time_block_complicated(10)|130.750`μs`|126.648`μs` `-3.14%`|129.966`μs` `-0.60%`|
| 833 |bench_random.Permutation.time_permutation_int|171.020`μs`|165.673`μs` `-3.13%`|172.766`μs` `1.02%`|
| 834 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'complex64')|13.611`μs`|13.186`μs` `-3.12%`|13.600`μs` `-0.08%`|
| 835 |bench_shape_base.Block2D.time_block2d((256, 256), 'uint32', (2, 2))|310.939`μs`|301.230`μs` `-3.12%`|306.776`μs` `-1.34%`|
| 836 |bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype(1)|2.561`μs`|2.481`μs` `-3.10%`|2.535`μs` `-1.01%`|
| 837 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint32'>, 2047])|336.609`μs`|326.194`μs` `-3.09%`|341.148`μs` `1.35%`|
| 838 |bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'numpy.int8'>)|62.724`μs`|60.793`μs` `-3.08%`|69.981`μs` `11.57%`|
| 839 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint16'>, 1024])|1.228`ms`|1.190`ms` `-3.05%`|1.314`ms` `7.00%`|
| 840 |bench_lib.Nan.time_nanpercentile(200, 90.0)|303.452`μs`|294.205`μs` `-3.05%`|298.516`μs` `-1.63%`|
| 841 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 4, 'd')|164.117`μs`|159.134`μs` `-3.04%`|162.566`μs` `-0.94%`|
| 842 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'longfloat')|21.638`μs`|20.981`μs` `-3.04%`|21.282`μs` `-1.65%`|
| 843 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 4, 'd')|187.808`μs`|182.125`μs` `-3.03%`|249.311`μs` `32.75%`|
| 844 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 1, 'f')|35.188`μs`|34.140`μs` `-2.98%`|34.674`μs` `-1.46%`|
| 845 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 1, 'd')|1.236`ms`|1.199`ms` `-2.96%`|1.278`ms` `3.38%`|
| 846 |bench_array_coercion.ArrayCoercionSmall.time_array_no_copy(range(0, 3))|5.782`μs`|5.612`μs` `-2.94%`|5.656`μs` `-2.17%`|
| 847 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 4, 'd')|126.825`μs`|123.098`μs` `-2.94%`|135.408`μs` `6.77%`|
| 848 |bench_core.Temporaries.time_large|4.007`ms`|3.890`ms` `-2.93%`|3.952`ms` `-1.37%`|
| 849 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 1, 'd')|82.039`μs`|79.649`μs` `-2.91%`|80.965`μs` `-1.31%`|
| 850 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 2, 'd')|1.461`ms`|1.419`ms` `-2.88%`|1.419`ms` `-2.85%`|
| 851 |bench_lib.Nan.time_nanprod(200000, 50.0)|2.313`ms`|2.247`ms` `-2.86%`|2.288`ms` `-1.10%`|
| 852 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint64'>, 1535])|335.415`μs`|325.867`μs` `-2.85%`|332.261`μs` `-0.94%`|
| 853 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 2, 'd')|64.652`μs`|62.825`μs` `-2.83%`|62.990`μs` `-2.57%`|
| 854 |bench_lib.Nan.time_nansum(200000, 90.0)|1.585`ms`|1.540`ms` `-2.80%`|1.555`ms` `-1.88%`|
| 855 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int16'>, 8)|10.362`μs`|10.071`μs` `-2.80%`|10.251`μs` `-1.07%`|
| 856 |bench_function_base.Sort.time_sort('merge', 'int64', ('uniform',))|13.868`μs`|13.480`μs` `-2.80%`|13.540`μs` `-2.37%`|
| 857 |bench_ufunc.Custom.time_nonzero|82.490`μs`|80.186`μs` `-2.79%`|81.041`μs` `-1.76%`|
| 858 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint32'>, 2047])|282.582`μs`|274.705`μs` `-2.79%`|284.674`μs` `0.74%`|
| 859 |bench_io.CopyTo.time_copyto|19.231`μs`|18.698`μs` `-2.77%`|18.886`μs` `-1.79%`|
| 860 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'complex256')|37.867`μs`|36.818`μs` `-2.77%`|37.039`μs` `-2.19%`|
| 861 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'complex256')|37.792`μs`|36.749`μs` `-2.76%`|36.953`μs` `-2.22%`|
| 862 |bench_lib.Nan.time_nancumprod(200, 2.0)|30.693`μs`|29.850`μs` `-2.75%`|30.022`μs` `-2.19%`|
| 863 |bench_indexing.IndexingStructured0D.time_array_slice|2.249`μs`|2.188`μs` `-2.72%`|2.226`μs` `-1.00%`|
| 864 |bench_shape_base.Block.time_block_complicated(1)|83.502`μs`|81.241`μs` `-2.71%`|82.017`μs` `-1.78%`|
| 865 |bench_shape_base.Block2D.time_block2d((32, 32), 'uint64', (4, 4))|146.565`μs`|142.600`μs` `-2.71%`|147.315`μs` `0.51%`|
| 866 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'complex256')|36.773`μs`|35.779`μs` `-2.70%`|36.104`μs` `-1.82%`|
| 867 |bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'numpy.int16'>)|2.812`μs`|2.737`μs` `-2.68%`|2.754`μs` `-2.05%`|
| 868 |bench_shape_base.Block2D.time_block2d((512, 512), 'uint32', (4, 4))|1.127`ms`|1.097`ms` `-2.68%`|1.106`ms` `-1.84%`|
| 869 |bench_reduce.ArgMax.time_argmax(<class 'bool'>)|10.049`μs`|9.781`μs` `-2.68%`|10.480`μs` `4.28%`|
| 870 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'float64')|9.748`μs`|9.488`μs` `-2.67%`|9.645`μs` `-1.06%`|
| 871 |bench_array_coercion.ArrayCoercionSmall.time_array(range(0, 3))|4.137`μs`|4.027`μs` `-2.66%`|4.059`μs` `-1.89%`|
| 872 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('complex128'), 30000)|23.156`ms`|22.541`ms` `-2.65%`|22.918`ms` `-1.03%`|
| 873 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 1, 'd')|2.318`ms`|2.257`ms` `-2.65%`|2.294`ms` `-1.02%`|
| 874 |bench_io.Copy.time_cont_assign('int8')|1.986`μs`|1.934`μs` `-2.64%`|2.116`μs` `6.53%`|
| 875 |bench_ufunc.Custom.time_not_bool|2.360`μs`|2.298`μs` `-2.64%`|2.384`μs` `1.00%`|
| 876 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 4, 'f')|97.917`μs`|95.330`μs` `-2.64%`|101.649`μs` `3.81%`|
| 877 |bench_shape_base.Block2D.time_block2d((512, 512), 'uint64', (2, 2))|2.119`ms`|2.063`ms` `-2.63%`|2.103`ms` `-0.73%`|
| 878 |bench_ufunc.UFunc.time_ufunc_types('trunc')|489.827`μs`|477.004`μs` `-2.62%`|483.027`μs` `-1.39%`|
| 879 |bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'bool'>)|26.261`μs`|25.577`μs` `-2.60%`|25.721`μs` `-2.05%`|
| 880 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 4, 'd')|178.587`μs`|173.940`μs` `-2.60%`|188.682`μs` `5.65%`|
| 881 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 4, 'd')|164.656`μs`|160.383`μs` `-2.60%`|177.137`μs` `7.58%`|
| 882 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 2, 'd')|63.960`μs`|62.307`μs` `-2.58%`|64.208`μs` `0.39%`|
| 883 |bench_lib.Nan.time_nanvar(200000, 0)|1.968`ms`|1.918`ms` `-2.57%`|1.936`ms` `-1.66%`|
| 884 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 1, 'd')|1.050`ms`|1.024`ms` `-2.53%`|1.054`ms` `0.32%`|
| 885 |bench_lib.Nan.time_nanstd(200, 2.0)|170.408`μs`|166.095`μs` `-2.53%`|169.033`μs` `-0.81%`|
| 886 |bench_ma.Concatenate.time_it('masked', 100)|507.100`μs`|494.277`μs` `-2.53%`|504.527`μs` `-0.51%`|
| 887 |bench_shape_base.Block2D.time_block2d((256, 256), 'uint64', (2, 2))|544.747`μs`|530.979`μs` `-2.53%`|537.949`μs` `-1.25%`|
| 888 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint32'>, 1024])|265.494`μs`|258.788`μs` `-2.53%`|288.908`μs` `8.82%`|
| 889 |bench_ma.Indexing.time_1d(False, 2, 1000)|15.680`μs`|15.288`μs` `-2.51%`|15.982`μs` `1.92%`|
| 890 |bench_shape_base.Block2D.time_block2d((512, 512), 'uint32', (2, 2))|1.011`ms`|986.191`μs` `-2.50%`|1.002`ms` `-0.90%`|
| 891 |bench_ufunc.UFunc.time_ufunc_types('copysign')|439.279`μs`|428.379`μs` `-2.48%`|434.204`μs` `-1.16%`|
| 892 |bench_ufunc.UFunc.time_ufunc_types('log2')|3.428`ms`|3.343`ms` `-2.47%`|3.387`ms` `-1.19%`|
| 893 |bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'numpy.int32'>)|3.560`μs`|3.472`μs` `-2.46%`|3.581`μs` `0.60%`|
| 894 |bench_shape_base.Block2D.time_block2d((256, 256), 'uint16', (2, 2))|192.834`μs`|188.109`μs` `-2.45%`|188.616`μs` `-2.19%`|
| 895 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'bool'>)|15.518`μs`|15.139`μs` `-2.44%`|15.192`μs` `-2.10%`|
| 896 |bench_io.Copy.time_memcpy_large_out_of_place('float64')|4.276`ms`|4.172`ms` `-2.44%`|4.381`ms` `2.45%`|
| 897 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'complex256')|37.247`μs`|36.339`μs` `-2.44%`|36.425`μs` `-2.21%`|
| 898 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint64'>, 1535])|440.739`μs`|430.025`μs` `-2.43%`|454.067`μs` `3.02%`|
| 899 |bench_ufunc.UFunc.time_ufunc_types('logical_xor')|605.234`μs`|590.672`μs` `-2.41%`|603.700`μs` `-0.25%`|
| 900 |bench_ufunc.Scalar.time_add_scalar_conv|3.117`μs`|3.042`μs` `-2.40%`|3.061`μs` `-1.77%`|
| 901 |bench_ma.Indexing.time_1d(False, 1, 1000)|15.308`μs`|14.940`μs` `-2.40%`|15.502`μs` `1.27%`|
| 902 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 4, 'd')|164.623`μs`|160.680`μs` `-2.40%`|163.734`μs` `-0.54%`|
| 903 |bench_lib.Nan.time_nanvar(200, 0.1)|159.279`μs`|155.472`μs` `-2.39%`|158.892`μs` `-0.24%`|
| 904 |bench_reduce.AddReduce.time_axis_1|11.893`ms`|11.609`ms` `-2.39%`|11.641`ms` `-2.12%`|
| 905 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 4, 'd')|1.328`ms`|1.296`ms` `-2.39%`|1.312`ms` `-1.14%`|
| 906 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 2, 'f')|928.143`μs`|906.008`μs` `-2.38%`|913.342`μs` `-1.59%`|
| 907 |bench_ufunc.UFunc.time_ufunc_types('square')|763.764`μs`|745.650`μs` `-2.37%`|748.936`μs` `-1.94%`|
| 908 |bench_random.RNG.time_32bit('Philox')|440.050`μs`|429.704`μs` `-2.35%`|499.796`μs` `13.58%`|
| 909 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 4, 'd')|2.633`ms`|2.571`ms` `-2.35%`|2.574`ms` `-2.23%`|
| 910 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 4, 'd')|1.017`ms`|993.384`μs` `-2.34%`|1.005`ms` `-1.24%`|
| 911 |bench_shape_base.Block2D.time_block2d((64, 64), 'uint32', (4, 4))|165.880`μs`|162.009`μs` `-2.33%`|164.541`μs` `-0.81%`|
| 912 |bench_shape_base.Block2D.time_block2d((256, 256), 'uint8', (2, 2))|131.309`μs`|128.273`μs` `-2.31%`|131.513`μs` `0.16%`|
| 913 |bench_function_base.Sort.time_sort('merge', 'int64', ('random',))|459.517`μs`|448.900`μs` `-2.31%`|449.113`μs` `-2.26%`|
| 914 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('object', 100)|59.146`μs`|57.784`μs` `-2.30%`|59.333`μs` `0.32%`|
| 915 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 2, 'f')|143.803`μs`|140.495`μs` `-2.30%`|146.366`μs` `1.78%`|
| 916 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 1, 'd')|1.028`ms`|1.005`ms` `-2.28%`|1.012`ms` `-1.57%`|
| 917 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'bool'>)|36.853`μs`|36.014`μs` `-2.28%`|37.622`μs` `2.09%`|
| 918 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'complex256')|36.994`μs`|36.153`μs` `-2.27%`|36.985`μs` `-0.02%`|
| 919 |bench_ufunc.UFunc.time_ufunc_types('less_equal')|582.678`μs`|569.584`μs` `-2.25%`|589.874`μs` `1.24%`|
| 920 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 4, 'd')|124.204`μs`|121.415`μs` `-2.25%`|124.294`μs` `0.07%`|
| 921 |bench_array_coercion.ArrayCoercionSmall.time_array_no_copy(array([5]))|1.807`μs`|1.766`μs` `-2.24%`|1.776`μs` `-1.71%`|
| 922 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 1, 'f')|2.268`ms`|2.217`ms` `-2.24%`|2.250`ms` `-0.82%`|
| 923 |bench_ufunc.UFunc.time_ufunc_types('conj')|683.888`μs`|668.600`μs` `-2.24%`|672.663`μs` `-1.64%`|
| 924 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 2, 'd')|1.583`ms`|1.548`ms` `-2.23%`|1.633`ms` `3.16%`|
| 925 |bench_lib.Nan.time_nanquantile(200, 90.0)|294.641`μs`|288.092`μs` `-2.22%`|295.121`μs` `0.16%`|
| 926 |bench_ufunc.UFunc.time_ufunc_types('greater_equal')|581.983`μs`|569.058`μs` `-2.22%`|580.711`μs` `-0.22%`|
| 927 |bench_ufunc.UFunc.time_ufunc_types('isnat')|647.137`ns`|632.926`ns` `-2.20%`|638.890`ns` `-1.27%`|
| 928 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 2, 'd')|101.110`μs`|98.890`μs` `-2.20%`|102.637`μs` `1.51%`|
| 929 |bench_lib.Nan.time_nanpercentile(200000, 90.0)|3.607`ms`|3.529`ms` `-2.19%`|3.551`ms` `-1.56%`|
| 930 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 1, 'f')|1.046`ms`|1.023`ms` `-2.18%`|1.026`ms` `-1.91%`|
| 931 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 4, 'd')|1.636`ms`|1.601`ms` `-2.17%`|1.614`ms` `-1.38%`|
| 932 |bench_shape_base.Block2D.time_block2d((512, 512), 'uint16', (4, 4))|654.825`μs`|640.662`μs` `-2.16%`|648.725`μs` `-0.93%`|
| 933 |bench_ma.UFunc.time_1d(True, False, 10)|65.570`μs`|64.161`μs` `-2.15%`|71.761`μs` `9.44%`|
| 934 |bench_overrides.ArrayFunction.time_mock_concatenate_mixed|1.310`μs`|1.282`μs` `-2.15%`|1.337`μs` `2.05%`|
| 935 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint16'>, 95])|248.221`μs`|242.907`μs` `-2.14%`|271.349`μs` `9.32%`|
| 936 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 1, 'd')|1.475`ms`|1.444`ms` `-2.14%`|1.680`ms` `13.89%`|
| 937 |bench_reduce.AddReduceSeparate.time_reduce(0, 'longfloat')|2.608`ms`|2.552`ms` `-2.14%`|2.668`ms` `2.30%`|
| 938 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 4, 'f')|1.467`ms`|1.436`ms` `-2.14%`|2.444`ms` `66.60%`|
| 939 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 2, 'f')|588.102`μs`|575.611`μs` `-2.12%`|579.755`μs` `-1.42%`|
| 940 |bench_ufunc.UFunc.time_ufunc_types('isnan')|181.488`μs`|177.635`μs` `-2.12%`|178.510`μs` `-1.64%`|
| 941 |bench_itemselection.PutMask.time_dense(False, 'int16')|4.063`μs`|3.977`μs` `-2.12%`|4.010`μs` `-1.32%`|
| 942 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 2, 'f')|503.542`μs`|492.891`μs` `-2.12%`|497.100`μs` `-1.28%`|
| 943 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 4, 'd')|162.422`μs`|158.988`μs` `-2.11%`|183.839`μs` `13.19%`|
| 944 |bench_itemselection.PutMask.time_dense(False, 'float32')|4.059`μs`|3.973`μs` `-2.11%`|3.996`μs` `-1.56%`|
| 945 |bench_itemselection.PutMask.time_sparse(True, 'complex64')|3.582`μs`|3.506`μs` `-2.11%`|3.560`μs` `-0.61%`|
| 946 |bench_function_base.Sort.time_sort('heap', 'float64', ('sorted_block', 1000))|617.717`μs`|604.859`μs` `-2.08%`|605.311`μs` `-2.01%`|
| 947 |bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), subok=True))|2.487`μs`|2.436`μs` `-2.08%`|2.467`μs` `-0.83%`|
| 948 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 2, 'f')|42.898`μs`|42.011`μs` `-2.07%`|42.449`μs` `-1.05%`|
| 949 |bench_itemselection.PutMask.time_sparse(False, 'int16')|4.038`μs`|3.954`μs` `-2.07%`|3.993`μs` `-1.10%`|
| 950 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 2, 'f')|150.670`μs`|147.556`μs` `-2.07%`|153.333`μs` `1.77%`|
| 951 |bench_scalar.ScalarMath.time_power_of_two('complex64')|65.603`μs`|64.249`μs` `-2.06%`|64.287`μs` `-2.01%`|
| 952 |bench_itemselection.PutMask.time_dense(False, 'complex256')|6.656`μs`|6.520`μs` `-2.05%`|6.550`μs` `-1.60%`|
| 953 |bench_function_base.Sort.time_sort('quick', 'float64', ('uniform',))|111.478`μs`|109.194`μs` `-2.05%`|109.300`μs` `-1.95%`|
| 954 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 2, 'd')|795.086`μs`|778.829`μs` `-2.04%`|789.257`μs` `-0.73%`|
| 955 |bench_core.CorrConv.time_convolve(50, 10, 'valid')|9.932`μs`|9.729`μs` `-2.04%`|9.846`μs` `-0.86%`|
| 956 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 4, 'f')|74.477`μs`|72.957`μs` `-2.04%`|75.114`μs` `0.86%`|
| 957 |bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'numpy.int64'>)|4.195`ms`|4.110`ms` `-2.02%`|4.233`ms` `0.91%`|
| 958 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('int64'), 30000)|442.146`ms`|433.200`ms` `-2.02%`|436.983`ms` `-1.17%`|
| 959 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 1, 'D')|15.778`μs`|15.460`μs` `-2.02%`|22.530`μs` `42.79%`|
| 960 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 2, 'D')|13.594`μs`|13.322`μs` `-2.00%`|13.374`μs` `-1.62%`|
| 961 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 1, 'f')|1.213`ms`|1.189`ms` `-2.00%`|1.199`ms` `-1.18%`|
| 962 |bench_lib.Nan.time_nanargmax(200, 2.0)|54.237`μs`|53.153`μs` `-2.00%`|54.390`μs` `0.28%`|
| 963 |bench_indexing.ScalarIndexing.time_index(2)|36.631`μs`|35.900`μs` `-2.00%`|36.616`μs` `-0.04%`|
| 964 |bench_shape_base.Block2D.time_block2d((256, 256), 'uint32', (4, 4))|408.108`μs`|399.962`μs` `-2.00%`|412.134`μs` `0.99%`|
| 965 |bench_shape_base.Block2D.time_block2d((16, 16), 'uint8', (2, 2))|45.029`μs`|44.131`μs` `-1.99%`|44.441`μs` `-1.30%`|
| 966 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('int64'), 3000)|43.349`ms`|42.487`ms` `-1.99%`|43.443`ms` `0.22%`|
| 967 |bench_indexing.IndexingStructured0D.time_scalar_slice|4.017`μs`|3.937`μs` `-1.99%`|3.965`μs` `-1.28%`|
| 968 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint16'>, 8)|11.770`μs`|11.537`μs` `-1.98%`|11.649`μs` `-1.03%`|
| 969 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 2, 'd')|2.350`ms`|2.304`ms` `-1.96%`|2.319`ms` `-1.33%`|
| 970 |bench_ufunc.UFunc.time_ufunc_types('nextafter')|692.646`μs`|679.073`μs` `-1.96%`|741.007`μs` `6.98%`|
| 971 |bench_shape_base.Block2D.time_block2d((256, 256), 'uint16', (4, 4))|286.646`μs`|281.030`μs` `-1.96%`|293.447`μs` `2.37%`|
| 972 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 4, 'd')|164.626`μs`|161.402`μs` `-1.96%`|162.328`μs` `-1.40%`|
| 973 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 2, 'F')|17.855`μs`|17.506`μs` `-1.96%`|32.230`μs` `80.51%`|
| 974 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 4, 'd')|1.411`ms`|1.383`ms` `-1.94%`|2.221`ms` `57.45%`|
| 975 |bench_array_coercion.ArrayCoercionSmall.time_array_subok(1)|2.519`μs`|2.470`μs` `-1.94%`|2.534`μs` `0.58%`|
| 976 |bench_ma.Concatenate.time_it('unmasked+masked', 100)|662.212`μs`|649.381`μs` `-1.94%`|697.319`μs` `5.30%`|
| 977 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint16'>, 1024])|259.364`μs`|254.360`μs` `-1.93%`|296.142`μs` `14.18%`|
| 978 |bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint32', (2, 2))|1.846`ms`|1.811`ms` `-1.93%`|1.816`ms` `-1.62%`|
| 979 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 1, 'd')|54.013`μs`|52.974`μs` `-1.92%`|54.193`μs` `0.33%`|
| 980 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint8'>, 127])|167.584`μs`|164.360`μs` `-1.92%`|164.748`μs` `-1.69%`|
| 981 |bench_reduce.AnyAll.time_all_slow|9.739`μs`|9.552`μs` `-1.91%`|9.788`μs` `0.51%`|
| 982 |bench_lib.Nan.time_nanstd(200000, 0.1)|1.962`ms`|1.924`ms` `-1.91%`|1.954`ms` `-0.41%`|
| 983 |bench_function_base.Sort.time_sort('merge', 'int16', ('sorted_block', 100))|35.595`μs`|34.918`μs` `-1.90%`|36.452`μs` `2.41%`|
| 984 |bench_function_base.Median.time_even_small|72.097`μs`|70.731`μs` `-1.89%`|71.312`μs` `-1.09%`|
| 985 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 4, 'd')|1.153`ms`|1.131`ms` `-1.89%`|1.151`ms` `-0.19%`|
| 986 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'bool'>)|28.787`μs`|28.244`μs` `-1.89%`|28.507`μs` `-0.97%`|
| 987 |bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype(5)|2.903`μs`|2.848`μs` `-1.88%`|2.957`μs` `1.85%`|
| 988 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 1, 'd')|144.256`μs`|141.539`μs` `-1.88%`|143.035`μs` `-0.85%`|
| 989 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 4, 'd')|835.084`μs`|819.401`μs` `-1.88%`|1.623`ms` `94.40%`|
| 990 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 4, 'd')|223.125`μs`|218.935`μs` `-1.88%`|223.911`μs` `0.35%`|
| 991 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'numpy.int16'>)|3.966`ms`|3.892`ms` `-1.86%`|4.042`ms` `1.93%`|
| 992 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'float16')|5.038`μs`|4.945`μs` `-1.86%`|5.129`μs` `1.79%`|
| 993 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 2, 'f')|42.448`μs`|41.663`μs` `-1.85%`|42.482`μs` `0.08%`|
| 994 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 4, 'f')|618.885`μs`|607.450`μs` `-1.85%`|614.200`μs` `-0.76%`|
| 995 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'int64')|13.919`μs`|13.664`μs` `-1.84%`|13.694`μs` `-1.62%`|
| 996 |bench_ufunc.UFunc.time_ufunc_types('add')|858.901`μs`|843.175`μs` `-1.83%`|858.047`μs` `-0.10%`|
| 997 |bench_reduce.AnyAll.time_any_slow|10.299`μs`|10.112`μs` `-1.82%`|10.121`μs` `-1.73%`|
| 998 |bench_ufunc.CustomInplace.time_int_or|63.429`μs`|62.282`μs` `-1.81%`|62.989`μs` `-0.69%`|
| 999 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 4, 'd')|124.338`μs`|122.096`μs` `-1.80%`|128.796`μs` `3.59%`|
| 1000 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 4, 'f')|1.073`ms`|1.054`ms` `-1.80%`|1.059`ms` `-1.31%`|
| 1001 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 1, 'f')|592.923`μs`|582.272`μs` `-1.80%`|582.558`μs` `-1.75%`|
| 1002 |bench_shape_base.Block2D.time_block2d((128, 128), 'uint64', (2, 2))|191.164`μs`|187.734`μs` `-1.79%`|188.850`μs` `-1.21%`|
| 1003 |bench_reduce.AddReduceSeparate.time_reduce(0, 'float32')|200.730`μs`|197.129`μs` `-1.79%`|201.379`μs` `0.32%`|
| 1004 |bench_itemselection.PutMask.time_dense(False, 'int32')|4.072`μs`|3.999`μs` `-1.79%`|4.029`μs` `-1.05%`|
| 1005 |bench_ma.UFunc.time_1d(False, True, 1000)|81.085`μs`|79.634`μs` `-1.79%`|85.743`μs` `5.75%`|
| 1006 |bench_linalg.Linalg.time_op('svd', 'int16')|3.546`ms`|3.483`ms` `-1.79%`|3.510`ms` `-1.03%`|
| 1007 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 4, 'd')|95.832`μs`|94.121`μs` `-1.79%`|94.960`μs` `-0.91%`|
| 1008 |bench_itemselection.PutMask.time_sparse(True, 'complex256')|3.607`μs`|3.542`μs` `-1.78%`|3.621`μs` `0.39%`|
| 1009 |bench_ma.Concatenate.time_it('ndarray+masked', 2000)|71.615`ms`|70.339`ms` `-1.78%`|74.892`ms` `4.58%`|
| 1010 |bench_function_base.Sort.time_argsort('heap', 'float64', ('random',))|890.200`μs`|874.383`μs` `-1.78%`|880.675`μs` `-1.07%`|
| 1011 |bench_itemselection.PutMask.time_sparse(True, 'longfloat')|3.609`μs`|3.546`μs` `-1.77%`|3.607`μs` `-0.07%`|
| 1012 |bench_lib.Nan.time_nanquantile(200, 2.0)|287.762`μs`|282.697`μs` `-1.76%`|290.319`μs` `0.89%`|
| 1013 |bench_lib.Nan.time_nanstd(200, 50.0)|171.102`μs`|168.113`μs` `-1.75%`|190.693`μs` `11.45%`|
| 1014 |bench_core.PackBits.time_packbits(<class 'numpy.uint64'>)|64.595`μs`|63.481`μs` `-1.73%`|64.021`μs` `-0.89%`|
| 1015 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 2, 'd')|179.488`μs`|176.399`μs` `-1.72%`|177.340`μs` `-1.20%`|
| 1016 |bench_linalg.Einsum.time_einsum_mul(<class 'numpy.float32'>)|957.791`μs`|941.327`μs` `-1.72%`|1.025`ms` `7.05%`|
| 1017 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 4, 'f')|50.038`μs`|49.183`μs` `-1.71%`|49.222`μs` `-1.63%`|
| 1018 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 4, 'f')|1.138`ms`|1.119`ms` `-1.70%`|1.124`ms` `-1.20%`|
| 1019 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 4, 'f')|61.353`μs`|60.312`μs` `-1.70%`|60.465`μs` `-1.45%`|
| 1020 |bench_array_coercion.ArrayCoercionSmall.time_asarray(range(0, 3))|4.105`μs`|4.036`μs` `-1.70%`|4.052`μs` `-1.31%`|
| 1021 |bench_lib.Nan.time_nanquantile(200, 0)|275.185`μs`|270.528`μs` `-1.69%`|283.644`μs` `3.07%`|
| 1022 |bench_lib.Nan.time_nanpercentile(200, 2.0)|297.440`μs`|292.450`μs` `-1.68%`|298.134`μs` `0.23%`|
| 1023 |bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint8', (4, 4))|743.728`μs`|731.257`μs` `-1.68%`|755.971`μs` `1.65%`|
| 1024 |bench_linalg.Linalg.time_op('norm', 'int64')|88.567`μs`|87.082`μs` `-1.68%`|88.968`μs` `0.45%`|
| 1025 |bench_function_base.Sort.time_sort('heap', 'int16', ('sorted_block', 1000))|495.632`μs`|487.346`μs` `-1.67%`|494.777`μs` `-0.17%`|
| 1026 |bench_ufunc.UFunc.time_ufunc_types('arctan')|3.570`ms`|3.511`ms` `-1.67%`|3.549`ms` `-0.58%`|
| 1027 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint16'>, 1024])|342.684`μs`|336.971`μs` `-1.67%`|364.003`μs` `6.22%`|
| 1028 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 1, 'f')|36.200`μs`|35.599`μs` `-1.66%`|36.086`μs` `-0.31%`|
| 1029 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 2, 'f')|55.523`μs`|54.601`μs` `-1.66%`|61.897`μs` `11.48%`|
| 1030 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 4, 'd')|1.582`ms`|1.556`ms` `-1.66%`|1.564`ms` `-1.12%`|
| 1031 |bench_shape_base.Block2D.time_block2d((256, 256), 'uint64', (4, 4))|642.950`μs`|632.318`μs` `-1.65%`|641.944`μs` `-0.16%`|
| 1032 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'numpy.int64'>)|6.059`ms`|5.959`ms` `-1.65%`|6.238`ms` `2.95%`|
| 1033 |bench_lib.Nan.time_nancumprod(200, 0)|30.825`μs`|30.318`μs` `-1.64%`|30.567`μs` `-0.84%`|
| 1034 |bench_random.Random.time_rng('weibull 1')|540.710`μs`|531.855`μs` `-1.64%`|542.216`μs` `0.28%`|
| 1035 |bench_lib.Nan.time_nanargmin(200, 0)|54.301`μs`|53.413`μs` `-1.63%`|54.060`μs` `-0.44%`|
| 1036 |bench_ma.Concatenate.time_it('ndarray', 100)|422.328`μs`|415.462`μs` `-1.63%`|421.850`μs` `-0.11%`|
| 1037 |bench_ma.Concatenate.time_it('ndarray', 2000)|54.918`ms`|54.031`ms` `-1.62%`|56.126`ms` `2.20%`|
| 1038 |bench_itemselection.PutMask.time_dense(True, 'int32')|3.781`μs`|3.720`μs` `-1.61%`|3.755`μs` `-0.67%`|
| 1039 |bench_linalg.Einsum.time_einsum_noncon_outer(<class 'numpy.float64'>)|7.823`ms`|7.698`ms` `-1.60%`|7.716`ms` `-1.37%`|
| 1040 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'complex256')|36.733`μs`|36.148`μs` `-1.59%`|36.563`μs` `-0.46%`|
| 1041 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint16'>, 95])|621.365`μs`|611.506`μs` `-1.59%`|659.977`μs` `6.21%`|
| 1042 |bench_function_base.Sort.time_sort('merge', 'float64', ('uniform',))|16.279`μs`|16.021`μs` `-1.59%`|16.193`μs` `-0.53%`|
| 1043 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 1, 'd')|39.575`μs`|38.949`μs` `-1.58%`|39.294`μs` `-0.71%`|
| 1044 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 4, 'f')|66.620`μs`|65.569`μs` `-1.58%`|66.308`μs` `-0.47%`|
| 1045 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int32', 10)|13.706`μs`|13.491`μs` `-1.56%`|13.784`μs` `0.57%`|
| 1046 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 4, 'd')|239.693`μs`|235.993`μs` `-1.54%`|248.618`μs` `3.72%`|
| 1047 |bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'numpy.int32'>)|78.581`μs`|77.369`μs` `-1.54%`|77.688`μs` `-1.14%`|
| 1048 |bench_function_base.Sort.time_sort('merge', 'int64', ('ordered',))|13.711`μs`|13.500`μs` `-1.54%`|13.606`μs` `-0.76%`|
| 1049 |bench_indexing.ScalarIndexing.time_assign(1)|27.224`μs`|26.806`μs` `-1.54%`|26.849`μs` `-1.38%`|
| 1050 |bench_ufunc.UFunc.time_ufunc_types('multiply')|874.600`μs`|861.216`μs` `-1.53%`|869.925`μs` `-0.53%`|
| 1051 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'int32')|7.406`μs`|7.294`μs` `-1.51%`|7.296`μs` `-1.49%`|
| 1052 |bench_function_base.Sort.time_sort('heap', 'int16', ('sorted_block', 10))|513.129`μs`|505.430`μs` `-1.50%`|514.605`μs` `0.29%`|
| 1053 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'float16')|7.267`μs`|7.158`μs` `-1.50%`|7.164`μs` `-1.42%`|
| 1054 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 4, 'd')|124.975`μs`|123.102`μs` `-1.50%`|126.523`μs` `1.24%`|
| 1055 |bench_scalar.ScalarMath.time_addition_pyint('float32')|13.621`μs`|13.418`μs` `-1.49%`|13.557`μs` `-0.47%`|
| 1056 |bench_ufunc.UFunc.time_ufunc_types('fmin')|915.809`μs`|902.259`μs` `-1.48%`|903.050`μs` `-1.39%`|
| 1057 |bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs(range(0, 3))|4.538`μs`|4.471`μs` `-1.48%`|4.556`μs` `0.39%`|
| 1058 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 4, 'f')|1.145`ms`|1.128`ms` `-1.47%`|1.159`ms` `1.23%`|
| 1059 |bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'numpy.int16'>)|19.336`μs`|19.052`μs` `-1.47%`|19.203`μs` `-0.69%`|
| 1060 |bench_io.LoadtxtCSVDateTime.time_loadtxt_csv_datetime(20)|34.440`μs`|33.935`μs` `-1.47%`|34.316`μs` `-0.36%`|
| 1061 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'longfloat')|20.756`μs`|20.453`μs` `-1.46%`|20.826`μs` `0.34%`|
| 1062 |bench_ma.UFunc.time_1d(True, True, 1000)|66.554`μs`|65.583`μs` `-1.46%`|67.085`μs` `0.80%`|
| 1063 |bench_function_base.Sort.time_sort('merge', 'float64', ('sorted_block', 1000))|49.070`μs`|48.354`μs` `-1.46%`|52.401`μs` `6.79%`|
| 1064 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 4, 'f')|78.227`μs`|77.095`μs` `-1.45%`|77.727`μs` `-0.64%`|
| 1065 |bench_ufunc.UFunc.time_ufunc_types('abs')|1.062`ms`|1.046`ms` `-1.45%`|1.057`ms` `-0.48%`|
| 1066 |bench_function_base.Sort.time_sort('merge', 'int16', ('uniform',))|9.815`μs`|9.674`μs` `-1.44%`|9.777`μs` `-0.39%`|
| 1067 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 4, 'f')|485.331`μs`|478.345`μs` `-1.44%`|481.150`μs` `-0.86%`|
| 1068 |bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'numpy.int32'>)|4.755`ms`|4.687`ms` `-1.43%`|4.837`ms` `1.73%`|
| 1069 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 2, 'd')|1.919`ms`|1.892`ms` `-1.43%`|1.901`ms` `-0.94%`|
| 1070 |bench_ma.Indexing.time_1d(True, 2, 10)|17.055`μs`|16.812`μs` `-1.43%`|17.658`μs` `3.53%`|
| 1071 |bench_reduce.AddReduceSeparate.time_reduce(0, 'int32')|570.455`μs`|562.400`μs` `-1.41%`|568.200`μs` `-0.40%`|
| 1072 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 4, 'f')|977.811`μs`|964.092`μs` `-1.40%`|973.051`μs` `-0.49%`|
| 1073 |bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray(range(0, 3))|4.089`μs`|4.032`μs` `-1.39%`|4.118`μs` `0.71%`|
| 1074 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint16'>, 1535])|279.868`μs`|276.003`μs` `-1.38%`|320.446`μs` `14.50%`|
| 1075 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'complex256')|21.223`μs`|20.931`μs` `-1.38%`|21.485`μs` `1.23%`|
| 1076 |bench_function_base.Sort.time_argsort('quick', 'float64', ('sorted_block', 100))|459.417`μs`|453.113`μs` `-1.37%`|457.067`μs` `-0.51%`|
| 1077 |bench_ma.Indexing.time_0d(False, 2, 10)|15.655`μs`|15.440`μs` `-1.37%`|15.821`μs` `1.06%`|
| 1078 |bench_shape_base.Block2D.time_block2d((64, 64), 'uint16', (4, 4))|147.022`μs`|145.036`μs` `-1.35%`|145.959`μs` `-0.72%`|
| 1079 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 2, 'd')|1.951`ms`|1.925`ms` `-1.35%`|1.931`ms` `-1.05%`|
| 1080 |bench_lib.Nan.time_nansum(200, 0)|35.664`μs`|35.184`μs` `-1.35%`|35.547`μs` `-0.33%`|
| 1081 |bench_ufunc.Scalar.time_add_scalar|1.745`μs`|1.722`μs` `-1.34%`|1.763`μs` `0.99%`|
| 1082 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 4, 'f')|159.818`μs`|157.690`μs` `-1.33%`|160.734`μs` `0.57%`|
| 1083 |bench_itemselection.PutMask.time_dense(False, 'float64')|4.378`μs`|4.319`μs` `-1.33%`|4.443`μs` `1.50%`|
| 1084 |bench_itemselection.PutMask.time_sparse(True, 'float16')|3.730`μs`|3.680`μs` `-1.32%`|3.874`μs` `3.87%`|
| 1085 |bench_shape_base.Block2D.time_block2d((128, 128), 'uint16', (2, 2))|97.900`μs`|96.616`μs` `-1.31%`|99.599`μs` `1.74%`|
| 1086 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 1, 'd')|53.287`μs`|52.591`μs` `-1.31%`|54.348`μs` `1.99%`|
| 1087 |bench_io.Copy.time_memcpy_large_out_of_place('float32')|2.422`ms`|2.391`ms` `-1.30%`|2.703`ms` `11.60%`|
| 1088 |bench_ma.UFunc.time_1d(False, False, 1000)|40.381`μs`|39.861`μs` `-1.29%`|40.272`μs` `-0.27%`|
| 1089 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int64', 10)|13.842`μs`|13.664`μs` `-1.28%`|13.888`μs` `0.34%`|
| 1090 |bench_indexing.Indexing.time_op('indexes_rand_', 'I', '=1')|332.073`μs`|327.821`μs` `-1.28%`|331.459`μs` `-0.18%`|
| 1091 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'bool'>)|2.425`ms`|2.394`ms` `-1.28%`|2.555`ms` `5.37%`|
| 1092 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'longfloat')|13.526`μs`|13.353`μs` `-1.28%`|13.593`μs` `0.49%`|
| 1093 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint8'>, 95])|526.878`μs`|520.155`μs` `-1.28%`|538.630`μs` `2.23%`|
| 1094 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 2, 'f')|49.420`μs`|48.790`μs` `-1.28%`|50.669`μs` `2.53%`|
| 1095 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 1, 'f')|939.185`μs`|927.259`μs` `-1.27%`|927.342`μs` `-1.26%`|
| 1096 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float32', 10000)|2.839`ms`|2.803`ms` `-1.27%`|2.859`ms` `0.70%`|
| 1097 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'complex256')|21.471`μs`|21.199`μs` `-1.27%`|21.256`μs` `-1.00%`|
| 1098 |bench_core.CorrConv.time_convolve(1000, 10, 'same')|12.771`μs`|12.609`μs` `-1.27%`|12.802`μs` `0.24%`|
| 1099 |bench_ufunc.UFunc.time_ufunc_types('power')|10.557`ms`|10.424`ms` `-1.27%`|10.427`ms` `-1.24%`|
| 1100 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 4, 'f')|1.803`ms`|1.780`ms` `-1.26%`|1.792`ms` `-0.59%`|
| 1101 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 1, 'd')|78.657`μs`|77.675`μs` `-1.25%`|79.153`μs` `0.63%`|
| 1102 |bench_indexing.Indexing.time_op('indexes_rand_', 'np.ix_(I, I)', '')|1.660`ms`|1.639`ms` `-1.24%`|1.747`ms` `5.26%`|
| 1103 |bench_function_base.Sort.time_argsort('heap', 'int64', ('sorted_block', 100))|683.592`μs`|675.163`μs` `-1.23%`|680.069`μs` `-0.52%`|
| 1104 |bench_function_base.Percentile.time_percentile|313.163`μs`|309.306`μs` `-1.23%`|328.547`μs` `4.91%`|
| 1105 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int16'>, -43)|10.159`μs`|10.035`μs` `-1.22%`|10.150`μs` `-0.10%`|
| 1106 |bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint8', (2, 2))|595.074`μs`|587.811`μs` `-1.22%`|594.006`μs` `-0.18%`|
| 1107 |bench_ufunc.UFunc.time_ufunc_types('bitwise_not')|27.470`μs`|27.135`μs` `-1.22%`|27.347`μs` `-0.45%`|
| 1108 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 4, 'F')|16.906`μs`|16.701`μs` `-1.21%`|18.004`μs` `6.50%`|
| 1109 |bench_indexing.IndexingStructured0D.time_scalar_all|3.693`μs`|3.648`μs` `-1.21%`|3.654`μs` `-1.05%`|
| 1110 |bench_lib.Nan.time_nancumprod(200, 90.0)|34.685`μs`|34.269`μs` `-1.20%`|34.482`μs` `-0.59%`|
| 1111 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 4, 'd')|2.935`ms`|2.900`ms` `-1.20%`|2.912`ms` `-0.78%`|
| 1112 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 4, 'd')|178.294`μs`|176.164`μs` `-1.19%`|205.859`μs` `15.46%`|
| 1113 |bench_ma.Concatenate.time_it('unmasked', 2000)|47.712`ms`|47.147`ms` `-1.18%`|47.319`ms` `-0.82%`|
| 1114 |bench_ufunc.UFunc.time_ufunc_types('reciprocal')|924.934`μs`|914.050`μs` `-1.18%`|938.217`μs` `1.44%`|
| 1115 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 4, 'f')|361.304`μs`|357.087`μs` `-1.17%`|358.471`μs` `-0.78%`|
| 1116 |bench_core.CorrConv.time_correlate(50, 100, 'valid')|6.676`μs`|6.598`μs` `-1.16%`|7.190`μs` `7.70%`|
| 1117 |bench_ufunc.UFunc.time_ufunc_types('exp')|5.171`ms`|5.112`ms` `-1.15%`|5.123`ms` `-0.93%`|
| 1118 |bench_itemselection.PutMask.time_sparse(True, 'float64')|3.574`μs`|3.533`μs` `-1.14%`|3.608`μs` `0.97%`|
| 1119 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 4, 'd')|748.045`μs`|739.538`μs` `-1.14%`|764.538`μs` `2.20%`|
| 1120 |bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg(range(0, 3))|2.258`μs`|2.233`μs` `-1.14%`|2.265`μs` `0.30%`|
| 1121 |bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg([1])|2.256`μs`|2.230`μs` `-1.14%`|2.261`μs` `0.21%`|
| 1122 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 2, 'd')|800.694`μs`|791.615`μs` `-1.13%`|801.150`μs` `0.06%`|
| 1123 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 4, 'd')|107.982`μs`|106.758`μs` `-1.13%`|107.260`μs` `-0.67%`|
| 1124 |bench_shape_base.Block.time_no_lists(10)|48.107`μs`|47.562`μs` `-1.13%`|47.671`μs` `-0.91%`|
| 1125 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 2, 'f')|1.108`ms`|1.095`ms` `-1.13%`|2.309`ms` `108.45%`|
| 1126 |bench_indexing.ScalarIndexing.time_assign_cast(0)|38.909`μs`|38.472`μs` `-1.12%`|39.180`μs` `0.70%`|
| 1127 |bench_ufunc.UFunc.time_ufunc_types('fmod')|839.932`μs`|830.549`μs` `-1.12%`|835.546`μs` `-0.52%`|
| 1128 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 1, 'd')|664.924`μs`|657.506`μs` `-1.12%`|660.683`μs` `-0.64%`|
| 1129 |bench_ufunc.UFunc.time_ufunc_types('modf')|890.892`μs`|880.967`μs` `-1.11%`|886.842`μs` `-0.45%`|
| 1130 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 4, 'd')|165.976`μs`|164.147`μs` `-1.10%`|175.862`μs` `5.96%`|
| 1131 |bench_function_base.Sort.time_sort('quick', 'float64', ('random',))|465.130`μs`|460.027`μs` `-1.10%`|461.296`μs` `-0.82%`|
| 1132 |bench_itemselection.PutMask.time_sparse(False, 'complex256')|3.997`μs`|3.954`μs` `-1.09%`|4.054`μs` `1.42%`|
| 1133 |bench_core.PackBits.time_packbits_axis1(<class 'numpy.uint64'>)|1.227`ms`|1.214`ms` `-1.09%`|1.221`ms` `-0.55%`|
| 1134 |bench_itemselection.PutMask.time_dense(True, 'longfloat')|4.089`μs`|4.045`μs` `-1.08%`|4.124`μs` `0.85%`|
| 1135 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 4, 'd')|540.306`μs`|534.460`μs` `-1.08%`|560.051`μs` `3.65%`|
| 1136 |bench_ufunc_strides.AVX_ldexp.time_ufunc('d', 1)|57.563`μs`|56.941`μs` `-1.08%`|57.535`μs` `-0.05%`|
| 1137 |bench_function_base.Sort.time_sort('heap', 'int64', ('ordered',))|461.335`μs`|456.396`μs` `-1.07%`|463.961`μs` `0.57%`|
| 1138 |bench_core.Core.time_identity_3000|5.684`ms`|5.623`ms` `-1.06%`|5.628`ms` `-0.98%`|
| 1139 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 1, 'd')|1.209`ms`|1.196`ms` `-1.06%`|1.510`ms` `24.91%`|
| 1140 |bench_shape_base.Block2D.time_block2d((64, 64), 'uint64', (4, 4))|184.878`μs`|182.927`μs` `-1.06%`|185.424`μs` `0.30%`|
| 1141 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 2, 'd')|64.408`μs`|63.729`μs` `-1.05%`|64.648`μs` `0.37%`|
| 1142 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 1, 'f')|899.601`μs`|890.133`μs` `-1.05%`|965.801`μs` `7.36%`|
| 1143 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 2, 'f')|143.005`μs`|141.508`μs` `-1.05%`|143.205`μs` `0.14%`|
| 1144 |bench_itemselection.PutMask.time_dense(False, 'complex128')|4.749`μs`|4.700`μs` `-1.04%`|4.742`μs` `-0.14%`|
| 1145 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 1, 'd')|39.881`μs`|39.466`μs` `-1.04%`|39.526`μs` `-0.89%`|
| 1146 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'int16')|7.402`μs`|7.326`μs` `-1.03%`|7.443`μs` `0.55%`|
| 1147 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 1, 'f')|1.367`ms`|1.353`ms` `-1.03%`|2.408`ms` `76.12%`|
| 1148 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 2, 'd')|133.871`μs`|132.489`μs` `-1.03%`|135.087`μs` `0.91%`|
| 1149 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 2, 'f')|48.824`μs`|48.320`μs` `-1.03%`|48.580`μs` `-0.50%`|
| 1150 |bench_core.CorrConv.time_correlate(100000, 10, 'same')|258.062`μs`|255.402`μs` `-1.03%`|258.202`μs` `0.05%`|
| 1151 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 1, 'd')|159.312`μs`|157.670`μs` `-1.03%`|164.434`μs` `3.22%`|
| 1152 |bench_ma.UFunc.time_scalar(True, True, 100)|21.783`μs`|21.558`μs` `-1.03%`|22.302`μs` `2.38%`|
| 1153 |bench_ma.UFunc.time_scalar_1d(True, True, 1000)|81.060`μs`|80.226`μs` `-1.03%`|82.161`μs` `1.36%`|
| 1154 |bench_scalar.ScalarMath.time_multiplication('float64')|919.357`ns`|909.900`ns` `-1.03%`|920.482`ns` `0.12%`|
| 1155 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 4, 'd')|2.493`ms`|2.468`ms` `-1.02%`|2.476`ms` `-0.70%`|
| 1156 |bench_io.LoadtxtCSVDateTime.time_loadtxt_csv_datetime(20000)|15.943`ms`|15.782`ms` `-1.01%`|16.138`ms` `1.22%`|
| 1157 |bench_ma.UFunc.time_2d(False, False, 100)|60.178`μs`|59.570`μs` `-1.01%`|59.864`μs` `-0.52%`|
| 1158 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 2, 'f')|1.048`ms`|1.038`ms` `-1.01%`|1.085`ms` `3.49%`|
| 1159 |bench_linalg.Linalg.time_op('norm', 'complex64')|103.749`μs`|102.707`μs` `-1.00%`|104.734`μs` `0.95%`|
| 1160 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'bool'>)|15.205`μs`|15.052`μs` `-1.00%`|15.261`μs` `0.37%`|
| 1161 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 1, 'f')|1.381`ms`|1.367`ms` `-1.00%`|2.413`ms` `74.79%`|
| 1162 |bench_array_coercion.ArrayCoercionSmall.time_array_subok(5)|2.396`μs`|2.372`μs` `-1.00%`|2.413`μs` `0.70%`|
| 1163 |bench_shape_base.Block.time_nested(10)|135.301`μs`|133.951`μs` `-1.00%`|136.476`μs` `0.87%`|
| 1164 |bench_linalg.Linalg.time_op('det', 'int64')|265.979`μs`|263.327`μs` `-1.00%`|277.394`μs` `4.29%`|
| 1165 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 2, 'f')|42.623`μs`|42.200`μs` `-0.99%`|42.387`μs` `-0.55%`|
| 1166 |bench_indexing.IndexingSeparate.time_mmap_slicing|4.615`ms`|4.569`ms` `-0.99%`|4.599`ms` `-0.35%`|
| 1167 |bench_shape_base.Block2D.time_block2d((16, 16), 'uint32', (4, 4))|123.037`μs`|121.825`μs` `-0.98%`|122.760`μs` `-0.23%`|
| 1168 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 4, 'f')|1.786`ms`|1.769`ms` `-0.98%`|3.185`ms` `78.32%`|
| 1169 |bench_io.LoadtxtCSVSkipRows.time_skiprows_csv(500)|105.243`ms`|104.210`ms` `-0.98%`|104.222`ms` `-0.97%`|
| 1170 |bench_function_base.Sort.time_sort('quick', 'float64', ('sorted_block', 100))|386.403`μs`|382.670`μs` `-0.97%`|401.119`μs` `3.81%`|
| 1171 |bench_lib.Nan.time_nanargmax(200000, 2.0)|1.244`ms`|1.232`ms` `-0.97%`|1.232`ms` `-0.94%`|
| 1172 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 1, 'd')|126.088`μs`|124.872`μs` `-0.96%`|125.560`μs` `-0.42%`|
| 1173 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray(range(0, 3))|4.115`μs`|4.075`μs` `-0.96%`|4.122`μs` `0.18%`|
| 1174 |bench_io.LoadtxtCSVDateTime.time_loadtxt_csv_datetime(200)|179.482`μs`|177.764`μs` `-0.96%`|192.104`μs` `7.03%`|
| 1175 |bench_ma.Concatenate.time_it('ndarray+masked', 2)|149.936`μs`|148.501`μs` `-0.96%`|153.164`μs` `2.15%`|
| 1176 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 2, 'd')|1.742`ms`|1.725`ms` `-0.96%`|2.974`ms` `70.74%`|
| 1177 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 2, 'd')|158.103`μs`|156.606`μs` `-0.95%`|163.245`μs` `3.25%`|
| 1178 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint8'>, 95])|935.654`μs`|926.827`μs` `-0.94%`|960.145`μs` `2.62%`|
| 1179 |bench_function_base.Sort.time_sort('merge', 'float64', ('sorted_block', 100))|84.185`μs`|83.394`μs` `-0.94%`|83.993`μs` `-0.23%`|
| 1180 |bench_ma.Indexing.time_1d(False, 1, 100)|15.084`μs`|14.942`μs` `-0.94%`|16.297`μs` `8.04%`|
| 1181 |bench_function_base.Sort.time_sort('quick', 'float64', ('reversed',))|109.623`μs`|108.595`μs` `-0.94%`|110.230`μs` `0.55%`|
| 1182 |bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), array(3.)))|2.210`μs`|2.190`μs` `-0.93%`|2.193`μs` `-0.76%`|
| 1183 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 1, 'd')|777.673`μs`|770.436`μs` `-0.93%`|773.722`μs` `-0.51%`|
| 1184 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 2, 'd')|1.198`ms`|1.187`ms` `-0.93%`|1.230`ms` `2.69%`|
| 1185 |bench_core.Core.time_vstack_l|27.095`μs`|26.843`μs` `-0.93%`|27.342`μs` `0.91%`|
| 1186 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('bool'), 300000)|1.242`s`|1.231`s` `-0.92%`|1.235`s` `-0.55%`|
| 1187 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 4, 'd')|992.016`μs`|982.884`μs` `-0.92%`|1.160`ms` `16.91%`|
| 1188 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 1, 'f')|471.366`μs`|467.027`μs` `-0.92%`|467.254`μs` `-0.87%`|
| 1189 |bench_ufunc.UFunc.time_ufunc_types('cosh')|6.405`ms`|6.346`ms` `-0.92%`|6.369`ms` `-0.56%`|
| 1190 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint8'>, 64])|623.953`μs`|618.241`μs` `-0.92%`|619.212`μs` `-0.76%`|
| 1191 |bench_linalg.Eindot.time_inner_trans_a_ac|9.188`ms`|9.105`ms` `-0.90%`|9.130`ms` `-0.63%`|
| 1192 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 1, 'f')|1.065`ms`|1.056`ms` `-0.90%`|1.059`ms` `-0.57%`|
| 1193 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 1, 'f')|140.768`μs`|139.508`μs` `-0.90%`|156.672`μs` `11.30%`|
| 1194 |bench_lib.Nan.time_nanargmin(200000, 0)|1.187`ms`|1.176`ms` `-0.89%`|1.187`ms` `0.03%`|
| 1195 |bench_lib.Nan.time_nansum(200, 2.0)|35.329`μs`|35.015`μs` `-0.89%`|35.771`μs` `1.25%`|
| 1196 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 1, 'f')|139.841`μs`|138.608`μs` `-0.88%`|139.215`μs` `-0.45%`|
| 1197 |bench_itemselection.PutMask.time_dense(True, 'float16')|3.720`μs`|3.688`μs` `-0.88%`|3.693`μs` `-0.75%`|
| 1198 |bench_core.CorrConv.time_correlate(50, 10000, 'same')|435.488`μs`|431.671`μs` `-0.88%`|433.004`μs` `-0.57%`|
| 1199 |bench_function_base.Sort.time_argsort('heap', 'float64', ('ordered',))|523.170`μs`|518.605`μs` `-0.87%`|525.905`μs` `0.52%`|
| 1200 |bench_function_base.Sort.time_argsort('quick', 'int64', ('uniform',))|79.176`μs`|78.486`μs` `-0.87%`|78.723`μs` `-0.57%`|
| 1201 |bench_linalg.Eindot.time_matmul_trans_atc_a|26.042`ms`|25.816`ms` `-0.87%`|31.251`ms` `20.00%`|
| 1202 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint64'>, 1535])|300.803`μs`|298.197`μs` `-0.87%`|324.110`μs` `7.75%`|
| 1203 |bench_itemselection.PutMask.time_dense(True, 'float64')|3.744`μs`|3.712`μs` `-0.86%`|3.732`μs` `-0.34%`|
| 1204 |bench_lib.Nan.time_nanmedian(200, 50.0)|99.622`μs`|98.771`μs` `-0.86%`|98.983`μs` `-0.64%`|
| 1205 |bench_io.Copy.time_cont_assign('int16')|3.076`μs`|3.050`μs` `-0.84%`|3.094`μs` `0.58%`|
| 1206 |bench_io.Copy.time_strided_copy('float32')|12.500`μs`|12.395`μs` `-0.84%`|12.488`μs` `-0.10%`|
| 1207 |bench_core.Core.time_array_float_l1000_dtype|197.511`μs`|195.859`μs` `-0.84%`|202.238`μs` `2.39%`|
| 1208 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 4, 'f')|1.120`ms`|1.111`ms` `-0.84%`|1.191`ms` `6.34%`|
| 1209 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 2, 'f')|1.396`ms`|1.384`ms` `-0.83%`|1.386`ms` `-0.70%`|
| 1210 |bench_function_base.Sort.time_argsort('heap', 'float64', ('reversed',))|556.742`μs`|552.110`μs` `-0.83%`|569.283`μs` `2.25%`|
| 1211 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 1, 'd')|143.699`μs`|142.530`μs` `-0.81%`|146.014`μs` `1.61%`|
| 1212 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 4, 'f')|64.955`μs`|64.429`μs` `-0.81%`|64.486`μs` `-0.72%`|
| 1213 |bench_function_base.Median.time_odd_inplace|78.817`μs`|78.182`μs` `-0.81%`|79.310`μs` `0.63%`|
| 1214 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 4, 'd')|243.269`μs`|241.313`μs` `-0.80%`|243.321`μs` `0.02%`|
| 1215 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 2, 'd')|1.290`ms`|1.280`ms` `-0.80%`|2.070`ms` `60.47%`|
| 1216 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 4, 'd')|161.698`μs`|160.404`μs` `-0.80%`|165.269`μs` `2.21%`|
| 1217 |bench_ma.UFunc.time_scalar_1d(True, True, 10)|59.105`μs`|58.633`μs` `-0.80%`|58.924`μs` `-0.31%`|
| 1218 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 4, 'd')|1.870`ms`|1.855`ms` `-0.80%`|1.866`ms` `-0.21%`|
| 1219 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 2, 'd')|102.536`μs`|101.722`μs` `-0.79%`|105.505`μs` `2.90%`|
| 1220 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 2, 'f')|145.265`μs`|144.118`μs` `-0.79%`|146.177`μs` `0.63%`|
| 1221 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 1, 'd')|921.369`μs`|914.217`μs` `-0.78%`|984.926`μs` `6.90%`|
| 1222 |bench_ma.UFunc.time_2d(True, True, 1000)|3.890`ms`|3.860`ms` `-0.77%`|4.068`ms` `4.59%`|
| 1223 |bench_core.CorrConv.time_convolve(1000, 1000, 'full')|1.039`ms`|1.031`ms` `-0.77%`|1.034`ms` `-0.50%`|
| 1224 |bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'bool'>)|2.626`μs`|2.606`μs` `-0.77%`|2.608`μs` `-0.70%`|
| 1225 |bench_function_base.Sort.time_argsort('merge', 'float64', ('random',))|625.759`μs`|620.976`μs` `-0.76%`|625.682`μs` `-0.01%`|
| 1226 |bench_lib.Nan.time_nanmin(200000, 2.0)|100.825`μs`|100.058`μs` `-0.76%`|101.830`μs` `1.00%`|
| 1227 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 1, 'd')|77.909`μs`|77.317`μs` `-0.76%`|77.680`μs` `-0.29%`|
| 1228 |bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'bool'>)|210.737`μs`|209.137`μs` `-0.76%`|210.093`μs` `-0.31%`|
| 1229 |bench_reduce.MinMax.time_min(<class 'numpy.float64'>)|18.541`μs`|18.401`μs` `-0.76%`|18.524`μs` `-0.10%`|
| 1230 |bench_ma.UFunc.time_scalar_1d(False, True, 10)|79.250`μs`|78.650`μs` `-0.76%`|82.931`μs` `4.65%`|
| 1231 |bench_ufunc.UFunc.time_ufunc_types('positive')|706.480`μs`|701.140`μs` `-0.76%`|702.240`μs` `-0.60%`|
| 1232 |bench_random.RNG.time_raw('Philox')|1.044`ms`|1.036`ms` `-0.74%`|1.050`ms` `0.56%`|
| 1233 |bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'object'>)|20.577`ms`|20.425`ms` `-0.74%`|20.503`ms` `-0.36%`|
| 1234 |bench_array_coercion.ArrayCoercionSmall.time_array_no_copy(5)|2.389`μs`|2.371`μs` `-0.74%`|2.411`μs` `0.91%`|
| 1235 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 1, 'f')|587.817`μs`|583.505`μs` `-0.73%`|609.617`μs` `3.71%`|
| 1236 |bench_ma.Indexing.time_0d(False, 2, 1000)|15.483`μs`|15.370`μs` `-0.73%`|16.038`μs` `3.59%`|
| 1237 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 4, 'd')|1.847`ms`|1.833`ms` `-0.73%`|3.045`ms` `64.85%`|
| 1238 |bench_core.CorrConv.time_correlate(1000, 100, 'full')|94.649`μs`|93.966`μs` `-0.72%`|116.251`μs` `22.82%`|
| 1239 |bench_core.CorrConv.time_correlate(50, 100, 'same')|8.565`μs`|8.504`μs` `-0.72%`|8.664`μs` `1.16%`|
| 1240 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 4, 'd')|161.553`μs`|160.395`μs` `-0.72%`|170.065`μs` `5.27%`|
| 1241 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 2, 'd')|920.142`μs`|913.634`μs` `-0.71%`|920.592`μs` `0.05%`|
| 1242 |bench_overrides.ArrayFunction.time_mock_broadcast_to_numpy|868.801`ns`|862.687`ns` `-0.70%`|866.237`ns` `-0.30%`|
| 1243 |bench_app.MaxesOfDots.time_it|21.694`ms`|21.542`ms` `-0.70%`|24.800`ms` `14.32%`|
| 1244 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 1, 'd')|1.734`ms`|1.722`ms` `-0.70%`|3.010`ms` `73.63%`|
| 1245 |bench_ma.Indexing.time_0d(True, 2, 1000)|17.005`μs`|16.887`μs` `-0.70%`|17.775`μs` `4.52%`|
| 1246 |bench_lib.Nan.time_nanargmin(200000, 50.0)|2.267`ms`|2.251`ms` `-0.69%`|2.252`ms` `-0.66%`|
| 1247 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 1, 'D')|11.209`μs`|11.132`μs` `-0.69%`|11.146`μs` `-0.56%`|
| 1248 |bench_lib.Nan.time_nanpercentile(200, 50.0)|295.714`μs`|293.683`μs` `-0.69%`|302.949`μs` `2.45%`|
| 1249 |bench_ufunc_strides.LogisticRegression.time_train(<class 'numpy.float32'>)|4.103`s`|4.075`s` `-0.68%`|4.095`s` `-0.21%`|
| 1250 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 2, 'd')|99.635`μs`|98.957`μs` `-0.68%`|100.582`μs` `0.95%`|
| 1251 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 2, 'd')|2.465`ms`|2.448`ms` `-0.68%`|3.495`ms` `41.78%`|
| 1252 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 1, 'f')|492.649`μs`|489.323`μs` `-0.68%`|491.505`μs` `-0.23%`|
| 1253 |bench_lib.Nan.time_nansum(200000, 0.1)|1.079`ms`|1.072`ms` `-0.67%`|1.079`ms` `-0.03%`|
| 1254 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 2, 'd')|489.149`μs`|485.859`μs` `-0.67%`|498.548`μs` `1.92%`|
| 1255 |bench_reduce.AddReduceSeparate.time_reduce(1, 'complex128')|919.142`μs`|912.967`μs` `-0.67%`|937.009`μs` `1.94%`|
| 1256 |bench_lib.Nan.time_nancumsum(200, 50.0)|30.851`μs`|30.645`μs` `-0.67%`|30.750`μs` `-0.33%`|
| 1257 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 2, 'f')|349.610`μs`|347.270`μs` `-0.67%`|348.943`μs` `-0.19%`|
| 1258 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'int32')|9.612`μs`|9.548`μs` `-0.67%`|9.649`μs` `0.38%`|
| 1259 |bench_core.CorrConv.time_convolve(50, 1000, 'valid')|48.966`μs`|48.641`μs` `-0.67%`|48.650`μs` `-0.65%`|
| 1260 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('complex128', 100)|42.538`μs`|42.255`μs` `-0.66%`|42.408`μs` `-0.31%`|
| 1261 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 2, 'f')|468.378`μs`|465.275`μs` `-0.66%`|465.359`μs` `-0.64%`|
| 1262 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 4, 2, 'f')|38.449`μs`|38.195`μs` `-0.66%`|38.497`μs` `0.12%`|
| 1263 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray(1)|952.010`ns`|945.725`ns` `-0.66%`|978.517`ns` `2.78%`|
| 1264 |bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), array(3.), subok=True, where=True))|2.466`μs`|2.450`μs` `-0.65%`|2.484`μs` `0.72%`|
| 1265 |bench_function_base.Sort.time_argsort('quick', 'float64', ('sorted_block', 10))|464.844`μs`|461.823`μs` `-0.65%`|463.800`μs` `-0.22%`|
| 1266 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 2, 'd')|1.493`ms`|1.483`ms` `-0.63%`|1.540`ms` `3.20%`|
| 1267 |bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'numpy.int8'>)|19.997`μs`|19.870`μs` `-0.63%`|19.910`μs` `-0.43%`|
| 1268 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 4, 'd')|1.589`ms`|1.579`ms` `-0.62%`|1.589`ms` `-0.04%`|
| 1269 |bench_core.CorrConv.time_correlate(100000, 100, 'same')|9.051`ms`|8.995`ms` `-0.61%`|9.001`ms` `-0.55%`|
| 1270 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 1, 'd')|59.832`μs`|59.470`μs` `-0.60%`|59.568`μs` `-0.44%`|
| 1271 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint16'>, 1024])|263.834`μs`|262.259`μs` `-0.60%`|285.516`μs` `8.22%`|
| 1272 |bench_function_base.Sort.time_argsort('merge', 'int64', ('sorted_block', 100))|80.046`μs`|79.573`μs` `-0.59%`|81.053`μs` `1.26%`|
| 1273 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint64'>, 1024])|430.568`μs`|428.024`μs` `-0.59%`|449.192`μs` `4.33%`|
| 1274 |bench_ma.Concatenate.time_it('unmasked+masked', 2000)|65.563`ms`|65.183`ms` `-0.58%`|65.411`ms` `-0.23%`|
| 1275 |bench_ufunc.UFunc.time_ufunc_types('sin')|7.130`ms`|7.089`ms` `-0.58%`|7.107`ms` `-0.32%`|
| 1276 |bench_ufunc.UFunc.time_ufunc_types('mod')|944.290`μs`|938.872`μs` `-0.57%`|941.967`μs` `-0.25%`|
| 1277 |bench_random.Randint_dtype.time_randint_fast('bool')|36.287`μs`|36.080`μs` `-0.57%`|36.731`μs` `1.22%`|
| 1278 |bench_linalg.Eindot.time_inner_trans_a_a|9.164`ms`|9.112`ms` `-0.57%`|10.470`ms` `14.25%`|
| 1279 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 2, 'F')|28.507`μs`|28.345`μs` `-0.57%`|28.412`μs` `-0.33%`|
| 1280 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 4, 'd')|123.188`μs`|122.501`μs` `-0.56%`|125.981`μs` `2.27%`|
| 1281 |bench_core.CorrConv.time_correlate(100000, 1000, 'same')|103.076`ms`|102.505`ms` `-0.55%`|103.417`ms` `0.33%`|
| 1282 |bench_lib.Nan.time_nanquantile(200, 50.0)|290.954`μs`|289.350`μs` `-0.55%`|291.336`μs` `0.13%`|
| 1283 |bench_core.CorrConv.time_correlate(1000, 1000, 'full')|1.032`ms`|1.026`ms` `-0.55%`|1.170`ms` `13.33%`|
| 1284 |bench_random.RNG.time_32bit('MT19937')|308.395`μs`|306.703`μs` `-0.55%`|323.408`μs` `4.87%`|
| 1285 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 4, 1, 'f')|1.386`ms`|1.378`ms` `-0.55%`|2.375`ms` `71.39%`|
| 1286 |bench_core.Core.time_array_int_l1000|236.868`μs`|235.580`μs` `-0.54%`|238.014`μs` `0.48%`|
| 1287 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 1, 'f')|463.789`μs`|461.275`μs` `-0.54%`|461.796`μs` `-0.43%`|
| 1288 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 1, 'd')|2.328`ms`|2.315`ms` `-0.54%`|2.328`ms` `0.00%`|
| 1289 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint64'>, 1024])|327.294`μs`|325.579`μs` `-0.52%`|342.423`μs` `4.62%`|
| 1290 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 1, 'f')|34.004`μs`|33.825`μs` `-0.52%`|34.702`μs` `2.05%`|
| 1291 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 1, 'f')|2.171`ms`|2.160`ms` `-0.52%`|3.535`ms` `62.84%`|
| 1292 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'complex128')|21.493`μs`|21.381`μs` `-0.52%`|21.445`μs` `-0.23%`|
| 1293 |bench_ufunc.UFunc.time_ufunc_types('gcd')|180.553`μs`|179.623`μs` `-0.52%`|179.660`μs` `-0.49%`|
| 1294 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 4, 'd')|107.895`μs`|107.344`μs` `-0.51%`|107.514`μs` `-0.35%`|
| 1295 |bench_core.CorrConv.time_convolve(1000, 10, 'full')|12.719`μs`|12.655`μs` `-0.51%`|12.952`μs` `1.83%`|
| 1296 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 2, 'd')|1.184`ms`|1.179`ms` `-0.50%`|1.184`ms` `-0.08%`|
| 1297 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 4, 'D')|20.108`μs`|20.008`μs` `-0.50%`|20.735`μs` `3.11%`|
| 1298 |bench_core.UnpackBits.time_unpackbits_axis0|1.984`ms`|1.975`ms` `-0.49%`|1.980`ms` `-0.22%`|
| 1299 |bench_ufunc.UFunc.time_ufunc_types('isinf')|188.254`μs`|187.338`μs` `-0.49%`|196.186`μs` `4.21%`|
| 1300 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 4, 'd')|2.441`ms`|2.429`ms` `-0.48%`|2.431`ms` `-0.42%`|
| 1301 |bench_io.CopyTo.time_copyto_8_dense|69.384`μs`|69.053`μs` `-0.48%`|69.092`μs` `-0.42%`|
| 1302 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 2, 'd')|2.737`ms`|2.724`ms` `-0.48%`|2.739`ms` `0.09%`|
| 1303 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 4, 'd')|733.434`μs`|729.976`μs` `-0.47%`|730.163`μs` `-0.45%`|
| 1304 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 1, 'd')|750.629`μs`|747.174`μs` `-0.46%`|786.774`μs` `4.82%`|
| 1305 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'int16')|11.475`μs`|11.422`μs` `-0.46%`|11.428`μs` `-0.41%`|
| 1306 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 2, 'f')|42.088`μs`|41.897`μs` `-0.45%`|41.997`μs` `-0.22%`|
| 1307 |bench_records.Records.time_fromarrays_formats_as_list|106.941`ms`|106.459`ms` `-0.45%`|107.428`ms` `0.45%`|
| 1308 |bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg(array([5]))|2.256`μs`|2.246`μs` `-0.44%`|2.247`μs` `-0.39%`|
| 1309 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 4, 'd')|2.504`ms`|2.493`ms` `-0.44%`|2.504`ms` `0.00%`|
| 1310 |bench_overrides.ArrayFunction.time_mock_concatenate_many|2.120`μs`|2.111`μs` `-0.43%`|2.138`μs` `0.85%`|
| 1311 |bench_io.Copy.time_strided_assign('complex64')|32.657`μs`|32.525`μs` `-0.41%`|33.021`μs` `1.11%`|
| 1312 |bench_shape_base.Block2D.time_block2d((128, 128), 'uint32', (2, 2))|129.520`μs`|128.995`μs` `-0.41%`|129.304`μs` `-0.17%`|
| 1313 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 4, 'd')|974.454`μs`|970.551`μs` `-0.40%`|974.717`μs` `0.03%`|
| 1314 |bench_io.Copy.time_cont_assign('complex64')|15.607`μs`|15.545`μs` `-0.40%`|15.845`μs` `1.52%`|
| 1315 |bench_linalg.Eindot.time_dot_trans_a_atc|9.468`ms`|9.431`ms` `-0.40%`|9.456`ms` `-0.14%`|
| 1316 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 2, 'f')|1.092`ms`|1.088`ms` `-0.40%`|1.094`ms` `0.14%`|
| 1317 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 2, 'd')|1.897`ms`|1.890`ms` `-0.38%`|1.890`ms` `-0.37%`|
| 1318 |bench_ma.Indexing.time_0d(False, 1, 1000)|15.414`μs`|15.356`μs` `-0.38%`|16.517`μs` `7.16%`|
| 1319 |bench_lib.Nan.time_nanpercentile(200000, 2.0)|3.718`ms`|3.704`ms` `-0.37%`|3.749`ms` `0.84%`|
| 1320 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 2, 'd')|695.620`μs`|693.038`μs` `-0.37%`|765.851`μs` `10.10%`|
| 1321 |bench_linalg.Eindot.time_einsum_i_ij_j|551.747`μs`|549.700`μs` `-0.37%`|979.114`μs` `77.46%`|
| 1322 |bench_reduce.AddReduceSeparate.time_reduce(1, 'longfloat')|1.188`ms`|1.183`ms` `-0.37%`|1.200`ms` `1.04%`|
| 1323 |bench_function_base.Sort.time_argsort('quick', 'float64', ('random',))|552.705`μs`|550.663`μs` `-0.37%`|564.228`μs` `2.08%`|
| 1324 |bench_ma.UFunc.time_scalar(False, False, 10)|27.058`μs`|26.959`μs` `-0.37%`|27.379`μs` `1.19%`|
| 1325 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 100, <class 'numpy.int32'>)|20.021`μs`|19.948`μs` `-0.36%`|20.240`μs` `1.10%`|
| 1326 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'numpy.int16'>)|1.333`ms`|1.328`ms` `-0.36%`|1.347`ms` `1.04%`|
| 1327 |bench_scalar.ScalarMath.time_power_of_two('longfloat')|8.444`μs`|8.413`μs` `-0.36%`|8.433`μs` `-0.12%`|
| 1328 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint8'>, 64])|596.400`μs`|594.270`μs` `-0.36%`|598.682`μs` `0.38%`|
| 1329 |bench_ufunc.UFunc.time_ufunc_types('logical_and')|571.094`μs`|569.061`μs` `-0.36%`|571.558`μs` `0.08%`|
| 1330 |bench_ufunc.UFunc.time_ufunc_types('arccosh')|5.786`ms`|5.766`ms` `-0.35%`|5.770`ms` `-0.27%`|
| 1331 |bench_function_base.Sort.time_sort('merge', 'float64', ('reversed',))|15.303`μs`|15.251`μs` `-0.34%`|15.468`μs` `1.08%`|
| 1332 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 2, 'd')|926.077`μs`|922.967`μs` `-0.34%`|952.676`μs` `2.87%`|
| 1333 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 1, 'f')|60.801`μs`|60.597`μs` `-0.34%`|61.235`μs` `0.71%`|
| 1334 |bench_ma.Concatenate.time_it('ndarray+masked', 100)|664.137`μs`|661.912`μs` `-0.34%`|665.850`μs` `0.26%`|
| 1335 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint16'>, 1024])|250.231`μs`|249.402`μs` `-0.33%`|277.178`μs` `10.77%`|
| 1336 |bench_scalar.ScalarMath.time_addition_pyint('int16')|10.516`μs`|10.482`μs` `-0.33%`|10.698`μs` `1.72%`|
| 1337 |bench_function_base.Sort.time_sort('merge', 'float64', ('random',))|485.618`μs`|484.027`μs` `-0.33%`|487.777`μs` `0.44%`|
| 1338 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 4, 'f')|606.734`μs`|604.756`μs` `-0.33%`|618.534`μs` `1.94%`|
| 1339 |bench_io.LoadtxtCSVDateTime.time_loadtxt_csv_datetime(2000)|1.619`ms`|1.613`ms` `-0.32%`|1.623`ms` `0.25%`|
| 1340 |bench_ma.Indexing.time_1d(True, 1, 100)|16.434`μs`|16.381`μs` `-0.32%`|16.893`μs` `2.79%`|
| 1341 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 1, 'f')|931.601`μs`|928.675`μs` `-0.31%`|952.717`μs` `2.27%`|
| 1342 |bench_function_base.Sort.time_sort('quick', 'int64', ('ordered',))|56.740`μs`|56.568`μs` `-0.30%`|61.624`μs` `8.61%`|
| 1343 |bench_function_base.Sort.time_argsort('merge', 'float64', ('reversed',))|16.889`μs`|16.838`μs` `-0.30%`|17.084`μs` `1.15%`|
| 1344 |bench_ma.Concatenate.time_it('unmasked+masked', 2)|141.610`μs`|141.184`μs` `-0.30%`|159.686`μs` `12.76%`|
| 1345 |bench_function_base.Sort.time_argsort('heap', 'int16', ('random',))|825.893`μs`|823.431`μs` `-0.30%`|825.239`μs` `-0.08%`|
| 1346 |bench_io.Copy.time_strided_copy('float64')|15.191`μs`|15.147`μs` `-0.29%`|15.323`μs` `0.87%`|
| 1347 |bench_records.Records.time_fromstring_formats_as_list|16.495`ms`|16.448`ms` `-0.29%`|16.544`ms` `0.30%`|
| 1348 |bench_function_base.Sort.time_sort('heap', 'float64', ('random',))|711.093`μs`|709.073`μs` `-0.28%`|734.221`μs` `3.25%`|
| 1349 |bench_ma.UFunc.time_scalar(False, False, 1000)|26.855`μs`|26.779`μs` `-0.28%`|28.453`μs` `5.95%`|
| 1350 |bench_function_base.Sort.time_argsort('heap', 'int16', ('sorted_block', 100))|757.257`μs`|755.114`μs` `-0.28%`|757.864`μs` `0.08%`|
| 1351 |bench_random.Bounded.time_bounded('numpy', [<class 'numpy.uint16'>, 2047])|238.100`μs`|237.436`μs` `-0.28%`|303.721`μs` `27.56%`|
| 1352 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 2, 'd')|796.051`μs`|793.829`μs` `-0.28%`|804.508`μs` `1.06%`|
| 1353 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint64'>, 1024])|315.491`μs`|314.621`μs` `-0.28%`|341.444`μs` `8.23%`|
| 1354 |bench_ma.Indexing.time_1d(True, 1, 1000)|16.527`μs`|16.481`μs` `-0.27%`|16.959`μs` `2.62%`|
| 1355 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 2, 'd')|1.236`ms`|1.233`ms` `-0.27%`|1.278`ms` `3.39%`|
| 1356 |bench_records.Records.time_fromarrays_formats_as_string|132.813`ms`|132.451`ms` `-0.27%`|134.767`ms` `1.47%`|
| 1357 |bench_scalar.ScalarMath.time_addition('float64')|923.082`ns`|920.595`ns` `-0.27%`|921.621`ns` `-0.16%`|
| 1358 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 2, 'f')|599.340`μs`|597.728`μs` `-0.27%`|600.211`μs` `0.15%`|
| 1359 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 2, 'd')|74.812`μs`|74.619`μs` `-0.26%`|74.991`μs` `0.24%`|
| 1360 |bench_shape_base.Block2D.time_block2d((512, 512), 'uint8', (2, 2))|309.565`μs`|308.841`μs` `-0.23%`|311.215`μs` `0.53%`|
| 1361 |bench_core.CorrConv.time_correlate(1000, 1000, 'valid')|5.370`μs`|5.358`μs` `-0.22%`|5.570`μs` `3.72%`|
| 1362 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 4, 'f')|974.144`μs`|972.009`μs` `-0.22%`|987.551`μs` `1.38%`|
| 1363 |bench_random.Permutation.time_permutation_2d|2.207`ms`|2.202`ms` `-0.21%`|2.258`ms` `2.31%`|
| 1364 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 4, 'f')|66.176`μs`|66.038`μs` `-0.21%`|67.846`μs` `2.52%`|
| 1365 |bench_function_base.Sort.time_sort('heap', 'float64', ('reversed',))|477.495`μs`|476.527`μs` `-0.20%`|481.729`μs` `0.89%`|
| 1366 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint16'>, 95])|238.198`μs`|237.718`μs` `-0.20%`|281.628`μs` `18.23%`|
| 1367 |bench_lib.Nan.time_nanargmin(200000, 90.0)|1.645`ms`|1.642`ms` `-0.20%`|1.727`ms` `4.99%`|
| 1368 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 4, 'd')|1.351`ms`|1.348`ms` `-0.20%`|1.353`ms` `0.16%`|
| 1369 |bench_function_base.Sort.time_sort('quick', 'float64', ('ordered',))|72.095`μs`|71.953`μs` `-0.20%`|73.790`μs` `2.35%`|
| 1370 |bench_shape_base.Block2D.time_block2d((64, 64), 'uint16', (2, 2))|69.504`μs`|69.368`μs` `-0.20%`|71.941`μs` `3.51%`|
| 1371 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 1, 'd')|1.687`ms`|1.684`ms` `-0.19%`|2.870`ms` `70.10%`|
| 1372 |bench_ma.UFunc.time_2d(False, True, 10)|39.378`μs`|39.304`μs` `-0.19%`|39.847`μs` `1.19%`|
| 1373 |bench_io.LoadtxtCSVComments.time_comment_loadtxt_csv(10)|14.857`μs`|14.829`μs` `-0.19%`|14.951`μs` `0.63%`|
| 1374 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 2, 1, 'f')|1.709`ms`|1.706`ms` `-0.18%`|2.964`ms` `73.41%`|
| 1375 |bench_ma.UFunc.time_1d(False, False, 100)|35.833`μs`|35.768`μs` `-0.18%`|36.366`μs` `1.49%`|
| 1376 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 4, 'd')|2.531`ms`|2.526`ms` `-0.18%`|3.822`ms` `51.00%`|
| 1377 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float32', 100)|41.222`μs`|41.150`μs` `-0.17%`|41.362`μs` `0.34%`|
| 1378 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 2, 'f')|1.216`ms`|1.214`ms` `-0.17%`|1.217`ms` `0.12%`|
| 1379 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 2, 'f')|2.284`ms`|2.280`ms` `-0.16%`|2.312`ms` `1.22%`|
| 1380 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 4, 'f')|602.301`μs`|601.339`μs` `-0.16%`|603.228`μs` `0.15%`|
| 1381 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 1, 'd')|48.805`μs`|48.729`μs` `-0.16%`|48.881`μs` `0.16%`|
| 1382 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 1, 'd')|49.058`μs`|48.985`μs` `-0.15%`|51.210`μs` `4.39%`|
| 1383 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 1, 'f')|102.069`μs`|101.929`μs` `-0.14%`|103.940`μs` `1.83%`|
| 1384 |bench_linalg.Linalg.time_op('det', 'float64')|205.629`μs`|205.362`μs` `-0.13%`|217.642`μs` `5.84%`|
| 1385 |bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'numpy.int8'>)|139.194`μs`|139.014`μs` `-0.13%`|141.845`μs` `1.90%`|
| 1386 |bench_shape_base.Block2D.time_block2d((512, 512), 'uint64', (4, 4))|2.068`ms`|2.066`ms` `-0.12%`|2.079`ms` `0.54%`|
| 1387 |bench_io.Copy.time_memcpy('int8')|1.658`μs`|1.656`μs` `-0.12%`|1.658`μs` `-0.03%`|
| 1388 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint32'>, 1024])|441.108`μs`|440.587`μs` `-0.12%`|474.983`μs` `7.68%`|
| 1389 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 1, 'd')|1.398`ms`|1.397`ms` `-0.11%`|1.435`ms` `2.60%`|
| 1390 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 4, 'f')|1.251`ms`|1.249`ms` `-0.11%`|1.264`ms` `1.05%`|
| 1391 |bench_shape_base.Block2D.time_block2d((128, 128), 'uint32', (4, 4))|223.616`μs`|223.388`μs` `-0.10%`|226.736`μs` `1.40%`|
| 1392 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 2, 'D')|26.334`μs`|26.308`μs` `-0.10%`|26.362`μs` `0.10%`|
| 1393 |bench_io.Copy.time_strided_assign('int8')|5.720`μs`|5.714`μs` `-0.10%`|5.746`μs` `0.46%`|
| 1394 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 1, 'd')|145.132`μs`|144.995`μs` `-0.09%`|145.968`μs` `0.58%`|
| 1395 |bench_function_base.Sort.time_argsort('heap', 'int16', ('ordered',))|524.229`μs`|523.755`μs` `-0.09%`|524.580`μs` `0.07%`|
| 1396 |bench_function_base.Sort.time_sort('heap', 'float64', ('sorted_block', 100))|645.948`μs`|645.381`μs` `-0.09%`|675.240`μs` `4.53%`|
| 1397 |bench_ufunc_strides.AVX_ldexp.time_ufunc('d', 4)|58.179`μs`|58.129`μs` `-0.09%`|58.353`μs` `0.30%`|
| 1398 |bench_function_base.Sort.time_argsort('heap', 'float64', ('sorted_block', 100))|767.743`μs`|767.114`μs` `-0.08%`|768.507`μs` `0.10%`|
| 1399 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 2, 'd')|88.332`μs`|88.261`μs` `-0.08%`|88.835`μs` `0.57%`|
| 1400 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 1, 'f')|2.249`ms`|2.247`ms` `-0.07%`|3.817`ms` `69.70%`|
| 1401 |bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'object'>)|7.895`μs`|7.889`μs` `-0.07%`|8.696`μs` `10.14%`|
| 1402 |bench_function_base.Sort.time_sort('heap', 'int64', ('uniform',))|36.566`μs`|36.541`μs` `-0.07%`|37.932`μs` `3.73%`|
| 1403 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 2, 'f')|60.434`μs`|60.393`μs` `-0.07%`|61.198`μs` `1.26%`|
| 1404 |bench_random.Permutation.time_permutation_1d|170.170`μs`|170.058`μs` `-0.07%`|179.108`μs` `5.25%`|
| 1405 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 1, 'd')|928.369`μs`|927.800`μs` `-0.06%`|929.384`μs` `0.11%`|
| 1406 |bench_linalg.Linalg.time_op('norm', 'float16')|112.537`μs`|112.474`μs` `-0.06%`|113.087`μs` `0.49%`|
| 1407 |bench_function_base.Sort.time_sort('heap', 'int64', ('sorted_block', 1000))|604.799`μs`|604.506`μs` `-0.05%`|610.212`μs` `0.89%`|
| 1408 |bench_import.Import.time_numpy|118.142`ms`|118.121`ms` `-0.02%`|119.434`ms` `1.09%`|
| 1409 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 4, 'f')|507.555`μs`|507.505`μs` `-0.01%`|1.117`ms` `120.02%`|
| 1410 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 4, 'f')|1.208`ms`|483.823`μs` `-59.94%`|482.374`μs` `-60.06%`|
| 1411 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 4, 'f')|1.222`ms`|488.570`μs` `-60.03%`|488.338`μs` `-60.05%`|
| 1412 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 1, 'f')|1.145`ms`|462.004`μs` `-59.66%`|458.421`μs` `-59.97%`|
| 1413 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 2, 'D')|89.961`μs`|36.754`μs` `-59.14%`|36.315`μs` `-59.63%`|
| 1414 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 1, 'D')|76.447`μs`|34.580`μs` `-54.77%`|33.811`μs` `-55.77%`|
| 1415 |bench_core.CorrConv.time_correlate(100000, 10, 'valid')|581.819`μs`|273.097`μs` `-53.06%`|257.538`μs` `-55.74%`|
| 1416 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 2, 'f')|1.921`ms`|869.200`μs` `-54.76%`|866.162`μs` `-54.92%`|
| 1417 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 1, 'f')|1.867`ms`|864.777`μs` `-53.68%`|850.585`μs` `-54.44%`|
| 1418 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 2, 'f')|2.228`ms`|1.035`ms` `-53.53%`|1.021`ms` `-54.19%`|
| 1419 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 1, 'F')|70.906`μs`|32.904`μs` `-53.59%`|32.523`μs` `-54.13%`|
| 1420 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 2, 'F')|72.666`μs`|34.499`μs` `-52.52%`|33.786`μs` `-53.50%`|
| 1421 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 4, 'd')|2.298`ms`|1.092`ms` `-52.48%`|1.087`ms` `-52.68%`|
| 1422 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 4, 'f')|2.220`ms`|1.061`ms` `-52.21%`|1.058`ms` `-52.35%`|
| 1423 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 2, 'd')|2.124`ms`|1.034`ms` `-51.33%`|1.031`ms` `-51.49%`|
| 1424 |bench_lib.Nan.time_nanmin(200000, 50.0)|203.310`μs`|102.063`μs` `-49.80%`|98.751`μs` `-51.43%`|
| 1425 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 2, 'd')|1.800`ms`|909.662`μs` `-49.47%`|901.162`μs` `-49.94%`|
| 1426 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 1, 'd')|2.121`ms`|1.157`ms` `-45.47%`|1.153`ms` `-45.67%`|
| 1427 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 2, 'f')|1.055`ms`|584.644`μs` `-44.57%`|582.558`μs` `-44.77%`|
| 1428 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 2, 'd')|2.136`ms`|1.234`ms` `-42.21%`|1.184`ms` `-44.57%`|
| 1429 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 2, 2, 'f')|1.987`ms`|1.205`ms` `-39.37%`|1.104`ms` `-44.45%`|
| 1430 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 1, 'd')|1.292`ms`|768.436`μs` `-40.55%`|759.900`μs` `-41.21%`|
| 1431 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 4, 'd')|1.438`ms`|865.662`μs` `-39.79%`|856.758`μs` `-40.41%`|
| 1432 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 1, 'd')|1.177`ms`|1.172`ms` `-0.40%`|702.694`μs` `-40.29%`|
| 1433 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 4, 'd')|1.463`ms`|884.239`μs` `-39.56%`|875.580`μs` `-40.15%`|
| 1434 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 1, 'd')|3.104`ms`|1.980`ms` `-36.23%`|1.957`ms` `-36.97%`|
| 1435 |bench_linalg.Linalg.time_op('pinv', 'float32')|7.281`ms`|7.597`ms` `4.34%`|4.602`ms` `-36.79%`|
| 1436 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 1, 'd')|2.992`ms`|2.969`ms` `-0.76%`|1.912`ms` `-36.11%`|
| 1437 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 4, 'd')|3.222`ms`|2.105`ms` `-34.66%`|2.073`ms` `-35.65%`|
| 1438 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 1, 'd')|2.932`ms`|1.956`ms` `-33.26%`|1.888`ms` `-35.61%`|
| 1439 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 4, 'f')|2.774`ms`|1.822`ms` `-34.34%`|1.798`ms` `-35.18%`|
| 1440 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 4, 'd')|3.162`ms`|3.272`ms` `3.47%`|2.059`ms` `-34.90%`|
| 1441 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 4, 'f')|2.738`ms`|1.832`ms` `-33.10%`|1.806`ms` `-34.04%`|
| 1442 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 1, 'f')|2.590`ms`|1.745`ms` `-32.61%`|1.715`ms` `-33.78%`|
| 1443 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 1, 'f')|2.623`ms`|1.746`ms` `-33.43%`|1.740`ms` `-33.67%`|
| 1444 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 2, 'd')|2.951`ms`|2.967`ms` `0.52%`|1.974`ms` `-33.10%`|
| 1445 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 1, 'f')|2.566`ms`|2.593`ms` `1.02%`|1.749`ms` `-31.87%`|
| 1446 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 4, 'f')|2.656`ms`|2.707`ms` `1.93%`|1.822`ms` `-31.40%`|
| 1447 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 2, 2, 'f')|2.552`ms`|2.593`ms` `1.60%`|1.755`ms` `-31.23%`|
| 1448 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 1, 2, 'f')|2.638`ms`|2.589`ms` `-1.87%`|1.857`ms` `-29.59%`|
| 1449 |bench_ufunc.UFunc.time_ufunc_types('hypot')|1.358`ms`|1.298`ms` `-4.43%`|966.509`μs` `-28.85%`|
| 1450 |bench_core.CorrConv.time_correlate(50, 1000, 'same')|64.458`μs`|47.287`μs` `-26.64%`|47.031`μs` `-27.04%`|
| 1451 |bench_random.RNG.time_32bit('SFC64')|318.956`μs`|260.797`μs` `-18.23%`|234.936`μs` `-26.34%`|
| 1452 |bench_core.CorrConv.time_convolve(50, 10000, 'valid')|548.835`μs`|412.062`μs` `-24.92%`|410.584`μs` `-25.19%`|
| 1453 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 2, 'd')|190.849`μs`|173.030`μs` `-9.34%`|150.239`μs` `-21.28%`|
| 1454 |bench_ufunc.CustomScalar.time_add_scalar2(<class 'numpy.float32'>)|13.109`μs`|10.606`μs` `-19.10%`|10.485`μs` `-20.02%`|
| 1455 |bench_core.CorrConv.time_convolve(50, 1000, 'full')|63.735`μs`|51.620`μs` `-19.01%`|50.979`μs` `-20.01%`|
| 1456 |bench_ma.UFunc.time_2d(False, False, 1000)|736.749`μs`|596.859`μs` `-18.99%`|595.068`μs` `-19.23%`|
| 1457 |bench_core.CorrConv.time_convolve(1000, 100, 'full')|122.605`μs`|101.372`μs` `-17.32%`|100.028`μs` `-18.41%`|
| 1458 |bench_ufunc.UFunc.time_ufunc_types('ldexp')|248.875`μs`|210.257`μs` `-15.52%`|208.502`μs` `-16.22%`|
| 1459 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 4, 'f')|171.953`μs`|159.287`μs` `-7.37%`|147.535`μs` `-14.20%`|
| 1460 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint8'>, 127])|740.847`μs`|727.864`μs` `-1.75%`|644.444`μs` `-13.01%`|
| 1461 |bench_ufunc_strides.AVX_ldexp.time_ufunc('f', 4)|63.649`μs`|55.632`μs` `-12.60%`|55.543`μs` `-12.74%`|
| 1462 |bench_ufunc_strides.AVX_ldexp.time_ufunc('f', 2)|63.198`μs`|55.299`μs` `-12.50%`|55.171`μs` `-12.70%`|
| 1463 |bench_function_base.Median.time_odd_small|81.131`μs`|71.585`μs` `-11.77%`|71.008`μs` `-12.48%`|
| 1464 |bench_scalar.ScalarMath.time_power_of_two('float32')|71.430`μs`|63.450`μs` `-11.17%`|62.664`μs` `-12.27%`|
| 1465 |bench_random.Bounded.time_bounded('Philox', [<class 'numpy.uint8'>, 127])|741.085`μs`|737.840`μs` `-0.44%`|652.162`μs` `-12.00%`|
| 1466 |bench_io.Copy.time_strided_assign('complex128')|30.309`μs`|26.953`μs` `-11.07%`|26.910`μs` `-11.21%`|
| 1467 |bench_ufunc.UFunc.time_ufunc_types('floor_divide')|1.221`ms`|1.213`ms` `-0.63%`|1.085`ms` `-11.13%`|
| 1468 |bench_shape_base.Block.time_3d(10, 'block')|1.689`ms`|1.506`ms` `-10.82%`|1.502`ms` `-11.07%`|
| 1469 |bench_indexing.Indexing.time_op('indexes_', ':,I', '=1')|440.419`μs`|408.850`μs` `-7.17%`|393.115`μs` `-10.74%`|
| 1470 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 1, 'f')|47.708`μs`|43.117`μs` `-9.62%`|42.657`μs` `-10.59%`|
| 1471 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'float32')|7.804`μs`|7.281`μs` `-6.71%`|7.002`μs` `-10.28%`|
| 1472 |bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), 0))|6.204`μs`|5.590`μs` `-9.91%`|5.581`μs` `-10.05%`|
| 1473 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 1, 2, 'd')|166.994`μs`|160.412`μs` `-3.94%`|150.509`μs` `-9.87%`|
| 1474 |bench_array_coercion.ArrayCoercionSmall.time_array(1)|1.083`μs`|1.035`μs` `-4.42%`|977.342`ns` `-9.78%`|
| 1475 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 1, 'd')|85.273`μs`|79.508`μs` `-6.76%`|77.008`μs` `-9.69%`|
| 1476 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 4, 'f')|169.778`μs`|158.731`μs` `-6.51%`|153.395`μs` `-9.65%`|
| 1477 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint8'>, 127])|651.325`μs`|667.975`μs` `2.56%`|588.561`μs` `-9.64%`|
| 1478 |bench_ufunc.UFunc.time_ufunc_types('divmod')|1.533`ms`|1.405`ms` `-8.33%`|1.386`ms` `-9.60%`|
| 1479 |bench_lib.Nan.time_nanstd(200000, 0)|2.161`ms`|1.956`ms` `-9.49%`|1.954`ms` `-9.60%`|
| 1480 |bench_lib.Nan.time_nanprod(200000, 0.1)|1.361`ms`|1.257`ms` `-7.59%`|1.233`ms` `-9.37%`|
| 1481 |bench_lib.Nan.time_nanpercentile(200000, 0.1)|3.696`ms`|3.388`ms` `-8.33%`|3.351`ms` `-9.35%`|
| 1482 |bench_ufunc.UFunc.time_ufunc_types('rint')|997.269`μs`|932.884`μs` `-6.46%`|905.342`μs` `-9.22%`|
| 1483 |bench_function_base.Bincount.time_weights|696.893`μs`|648.662`μs` `-6.92%`|633.475`μs` `-9.10%`|
| 1484 |bench_function_base.Sort.time_argsort('merge', 'int64', ('sorted_block', 1000))|50.667`μs`|48.507`μs` `-4.26%`|46.210`μs` `-8.80%`|
| 1485 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 1, 'd')|40.874`μs`|38.517`μs` `-5.76%`|37.320`μs` `-8.69%`|
| 1486 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'float16')|8.917`μs`|8.203`μs` `-8.01%`|8.158`μs` `-8.51%`|
| 1487 |bench_ufunc.CustomInplace.time_float_add_temp|334.060`μs`|317.781`μs` `-4.87%`|305.856`μs` `-8.44%`|
| 1488 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 4, 'd')|176.672`μs`|163.981`μs` `-7.18%`|161.925`μs` `-8.35%`|
| 1489 |bench_core.CorrConv.time_correlate(1000, 1000, 'same')|854.640`μs`|786.686`μs` `-7.95%`|783.549`μs` `-8.32%`|
| 1490 |bench_core.CorrConv.time_correlate(50, 100, 'full')|10.131`μs`|9.655`μs` `-4.70%`|9.294`μs` `-8.26%`|
| 1491 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 1, 'f')|46.233`μs`|43.367`μs` `-6.20%`|42.603`μs` `-7.85%`|
| 1492 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 2, 'd')|163.150`μs`|154.575`μs` `-5.26%`|150.383`μs` `-7.83%`|
| 1493 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 4, 'f')|165.116`μs`|154.649`μs` `-6.34%`|152.341`μs` `-7.74%`|
| 1494 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 1, 'f')|32.841`μs`|33.345`μs` `1.54%`|30.415`μs` `-7.39%`|
| 1495 |bench_linalg.Einsum.time_einsum_contig_outstride0(<class 'numpy.float64'>)|154.923`μs`|147.641`μs` `-4.70%`|143.568`μs` `-7.33%`|
| 1496 |bench_array_coercion.ArrayCoercionSmall.time_array_no_copy(1)|2.650`μs`|2.683`μs` `1.24%`|2.456`μs` `-7.31%`|
| 1497 |bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), axis=0, dtype=None))|6.139`μs`|5.815`μs` `-5.28%`|5.705`μs` `-7.08%`|
| 1498 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 2, 'd')|188.360`μs`|175.244`μs` `-6.96%`|175.061`μs` `-7.06%`|
| 1499 |bench_random.Randint_dtype.time_randint_slow('uint64')|2.045`ms`|2.038`ms` `-0.36%`|1.901`ms` `-7.04%`|
| 1500 |bench_ufunc.UFunc.time_ufunc_types('signbit')|123.976`μs`|124.001`μs` `0.02%`|115.385`μs` `-6.93%`|
| 1501 |bench_lib.Nan.time_nanargmax(200000, 50.0)|2.343`ms`|2.194`ms` `-6.38%`|2.182`ms` `-6.89%`|
| 1502 |bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'bool'>)|45.739`μs`|43.653`μs` `-4.56%`|42.590`μs` `-6.88%`|
| 1503 |bench_random.Randint_dtype.time_randint_fast('uint64')|555.010`μs`|556.137`μs` `0.20%`|516.955`μs` `-6.86%`|
| 1504 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint8'>, 8)|11.184`μs`|10.537`μs` `-5.78%`|10.437`μs` `-6.68%`|
| 1505 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 1, 'd')|62.063`μs`|58.142`μs` `-6.32%`|57.933`μs` `-6.65%`|
| 1506 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 1, 'd')|115.283`μs`|115.779`μs` `0.43%`|107.711`μs` `-6.57%`|
| 1507 |bench_function_base.Sort.time_argsort('merge', 'float64', ('sorted_block', 100))|116.177`μs`|108.986`μs` `-6.19%`|108.662`μs` `-6.47%`|
| 1508 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int32', 10000)|1.591`ms`|1.631`ms` `2.55%`|1.488`ms` `-6.44%`|
| 1509 |bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'numpy.int8'>)|3.985`ms`|4.042`ms` `1.43%`|3.731`ms` `-6.37%`|
| 1510 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('multiply', 4, 'D')|30.467`μs`|30.171`μs` `-0.97%`|28.532`μs` `-6.35%`|
| 1511 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'float16')|8.307`μs`|7.978`μs` `-3.96%`|7.784`μs` `-6.29%`|
| 1512 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 4, 'd')|180.659`μs`|177.913`μs` `-1.52%`|169.468`μs` `-6.19%`|
| 1513 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'bool'>)|45.681`μs`|44.314`μs` `-2.99%`|42.853`μs` `-6.19%`|
| 1514 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'numpy.int8'>)|76.602`μs`|74.109`μs` `-3.25%`|72.035`μs` `-5.96%`|
| 1515 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'int64')|13.991`μs`|13.357`μs` `-4.53%`|13.170`μs` `-5.86%`|
| 1516 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 4, 4, 'd')|257.335`μs`|262.724`μs` `2.09%`|242.257`μs` `-5.86%`|
| 1517 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 1, 'd')|1.503`ms`|1.424`ms` `-5.29%`|1.416`ms` `-5.81%`|
| 1518 |bench_core.CorrConv.time_correlate(50, 1000, 'full')|52.502`μs`|49.727`μs` `-5.29%`|49.483`μs` `-5.75%`|
| 1519 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 1, 'f')|598.219`μs`|576.900`μs` `-3.56%`|563.900`μs` `-5.74%`|
| 1520 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'int64')|9.810`μs`|9.448`μs` `-3.69%`|9.249`μs` `-5.72%`|
| 1521 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'int64')|14.460`μs`|13.748`μs` `-4.92%`|13.635`μs` `-5.71%`|
| 1522 |bench_core.Temporaries.time_large2|3.926`ms`|4.121`ms` `4.95%`|3.703`ms` `-5.70%`|
| 1523 |bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'bool'>)|2.495`ms`|2.401`ms` `-3.77%`|2.353`ms` `-5.69%`|
| 1524 |bench_ufunc.UFunc.time_ufunc_types('bitwise_and')|42.687`μs`|40.321`μs` `-5.54%`|40.276`μs` `-5.65%`|
| 1525 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'float16')|11.717`μs`|11.255`μs` `-3.94%`|11.063`μs` `-5.58%`|
| 1526 |bench_function_base.Sort.time_argsort('heap', 'int64', ('ordered',))|460.496`μs`|441.344`μs` `-4.16%`|434.844`μs` `-5.57%`|
| 1527 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'complex128')|21.800`μs`|20.635`μs` `-5.34%`|20.599`μs` `-5.51%`|
| 1528 |bench_reduce.AddReduceSeparate.time_reduce(0, 'int16')|614.873`μs`|622.594`μs` `1.26%`|581.005`μs` `-5.51%`|
| 1529 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 2, 'd')|135.805`μs`|133.224`μs` `-1.90%`|128.375`μs` `-5.47%`|
| 1530 |bench_reduce.AddReduceSeparate.time_reduce(1, 'complex64')|497.055`μs`|495.874`μs` `-0.24%`|470.421`μs` `-5.36%`|
| 1531 |bench_ma.UFunc.time_1d(False, False, 10)|37.569`μs`|38.952`μs` `3.68%`|35.600`μs` `-5.24%`|
| 1532 |bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'bool'>)|1.738`μs`|1.673`μs` `-3.75%`|1.647`μs` `-5.23%`|
| 1533 |bench_array_coercion.ArrayCoercionSmall.time_array(array([5]))|1.101`μs`|1.093`μs` `-0.69%`|1.044`μs` `-5.18%`|
| 1534 |bench_itemselection.PutMask.time_sparse(False, 'int64')|4.205`μs`|4.077`μs` `-3.06%`|3.990`μs` `-5.13%`|
| 1535 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int8'>, -43)|9.630`μs`|9.299`μs` `-3.44%`|9.137`μs` `-5.12%`|
| 1536 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'int16')|8.414`μs`|8.526`μs` `1.33%`|7.986`μs` `-5.09%`|
| 1537 |bench_ufunc.CustomScalar.time_divide_scalar2_inplace(<class 'numpy.float32'>)|14.576`μs`|14.213`μs` `-2.49%`|13.866`μs` `-4.87%`|
| 1538 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 2, 'f')|143.834`μs`|139.875`μs` `-2.75%`|136.856`μs` `-4.85%`|
| 1539 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 2, 'f')|62.405`μs`|61.921`μs` `-0.78%`|59.378`μs` `-4.85%`|
| 1540 |bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), axis=0))|5.910`μs`|5.725`μs` `-3.14%`|5.626`μs` `-4.80%`|
| 1541 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'complex128')|21.904`μs`|21.382`μs` `-2.39%`|20.852`μs` `-4.80%`|
| 1542 |bench_ufunc.UFunc.time_ufunc_types('arccos')|6.509`ms`|6.295`ms` `-3.29%`|6.198`ms` `-4.79%`|
| 1543 |bench_shape_base.Block2D.time_block2d((512, 512), 'uint8', (4, 4))|424.950`μs`|406.677`μs` `-4.30%`|404.604`μs` `-4.79%`|
| 1544 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 4, 'f')|75.519`μs`|73.670`μs` `-2.45%`|71.944`μs` `-4.73%`|
| 1545 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint8'>, 127])|655.159`μs`|667.381`μs` `1.87%`|624.623`μs` `-4.66%`|
| 1546 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 1, 'f')|35.628`μs`|34.840`μs` `-2.21%`|33.970`μs` `-4.65%`|
| 1547 |bench_ufunc_strides.AVX_ldexp.time_ufunc('f', 1)|57.715`μs`|61.931`μs` `7.30%`|55.030`μs` `-4.65%`|
| 1548 |bench_ufunc.UFunc.time_ufunc_types('floor')|506.032`μs`|489.955`μs` `-3.18%`|482.505`μs` `-4.65%`|
| 1549 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'numpy.int64'>)|91.925`μs`|90.858`μs` `-1.16%`|87.662`μs` `-4.64%`|
| 1550 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 2, 'f')|143.176`μs`|138.914`μs` `-2.98%`|136.608`μs` `-4.59%`|
| 1551 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'float32')|7.567`μs`|7.367`μs` `-2.64%`|7.221`μs` `-4.57%`|
| 1552 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint32'>, 1024])|351.536`μs`|344.469`μs` `-2.01%`|335.584`μs` `-4.54%`|
| 1553 |bench_lib.Nan.time_nancumsum(200, 0)|31.405`μs`|30.216`μs` `-3.79%`|29.983`μs` `-4.53%`|
| 1554 |bench_ufunc.UFunc.time_ufunc_types('heaviside')|667.544`μs`|652.350`μs` `-2.28%`|637.443`μs` `-4.51%`|
| 1555 |bench_io.Copy.time_memcpy_large_out_of_place('int8')|958.200`μs`|924.425`μs` `-3.52%`|915.145`μs` `-4.49%`|
| 1556 |bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'numpy.int16'>)|75.194`μs`|75.528`μs` `0.44%`|71.871`μs` `-4.42%`|
| 1557 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 1, 'f')|45.850`μs`|43.861`μs` `-4.34%`|43.831`μs` `-4.40%`|
| 1558 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'float64')|19.944`μs`|19.823`μs` `-0.61%`|19.077`μs` `-4.35%`|
| 1559 |bench_function_base.Histogram1D.time_small_coverage|705.540`μs`|705.757`μs` `0.03%`|675.273`μs` `-4.29%`|
| 1560 |bench_lib.Nan.time_nanmedian(200000, 2.0)|3.434`ms`|3.566`ms` `3.82%`|3.288`ms` `-4.26%`|
| 1561 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 4, 'd')|158.079`μs`|153.184`μs` `-3.10%`|151.408`μs` `-4.22%`|
| 1562 |bench_core.Core.time_ones_100|5.167`μs`|4.988`μs` `-3.45%`|4.952`μs` `-4.16%`|
| 1563 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'complex128')|13.483`μs`|13.228`μs` `-1.89%`|12.924`μs` `-4.14%`|
| 1564 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 4, 'd')|191.974`μs`|261.730`μs` `36.34%`|184.049`μs` `-4.13%`|
| 1565 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 4, 'f')|614.301`μs`|595.190`μs` `-3.11%`|589.032`μs` `-4.11%`|
| 1566 |bench_io.Copy.time_strided_copy('complex128')|22.482`μs`|22.357`μs` `-0.56%`|21.558`μs` `-4.11%`|
| 1567 |bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray(array([5]))|383.567`ns`|389.719`ns` `1.60%`|367.815`ns` `-4.11%`|
| 1568 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 2, 'd')|64.800`μs`|67.208`μs` `3.72%`|62.152`μs` `-4.09%`|
| 1569 |bench_itemselection.PutMask.time_dense(True, 'complex64')|3.832`μs`|3.721`μs` `-2.90%`|3.677`μs` `-4.05%`|
| 1570 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'longfloat')|21.764`μs`|22.054`μs` `1.33%`|20.889`μs` `-4.02%`|
| 1571 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 2, 'd')|65.164`μs`|63.191`μs` `-3.03%`|62.550`μs` `-4.01%`|
| 1572 |bench_core.CorrConv.time_convolve(1000, 1000, 'valid')|11.791`μs`|11.541`μs` `-2.12%`|11.319`μs` `-4.00%`|
| 1573 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 2, 'f')|51.987`μs`|50.812`μs` `-2.26%`|49.920`μs` `-3.98%`|
| 1574 |bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'numpy.int32'>)|164.573`μs`|165.037`μs` `0.28%`|158.058`μs` `-3.96%`|
| 1575 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'numpy.int8'>)|1.309`ms`|1.310`ms` `0.11%`|1.257`ms` `-3.95%`|
| 1576 |bench_lib.Nan.time_nanargmax(200, 90.0)|55.781`μs`|53.891`μs` `-3.39%`|53.581`μs` `-3.94%`|
| 1577 |bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs(1)|1.353`μs`|1.348`μs` `-0.36%`|1.299`μs` `-3.94%`|
| 1578 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'float32')|10.371`μs`|10.391`μs` `0.19%`|9.963`μs` `-3.94%`|
| 1579 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('subtract', 4, 'D')|28.833`μs`|28.460`μs` `-1.29%`|27.713`μs` `-3.89%`|
| 1580 |bench_linalg.Linalg.time_op('det', 'complex64')|554.800`μs`|558.847`μs` `0.73%`|533.255`μs` `-3.88%`|
| 1581 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 1, 'f')|44.500`μs`|45.116`μs` `1.38%`|42.778`μs` `-3.87%`|
| 1582 |bench_ufunc.UFunc.time_ufunc_types('bitwise_or')|41.303`μs`|41.898`μs` `1.44%`|39.709`μs` `-3.86%`|
| 1583 |bench_ufunc.CustomInplace.time_char_or_temp|268.273`μs`|263.574`μs` `-1.75%`|257.965`μs` `-3.84%`|
| 1584 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 4, 'f')|114.300`μs`|113.582`μs` `-0.63%`|109.933`μs` `-3.82%`|
| 1585 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint16'>, 43)|11.905`μs`|11.475`μs` `-3.61%`|11.453`μs` `-3.79%`|
| 1586 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 2, 'f')|506.042`μs`|499.300`μs` `-1.33%`|487.005`μs` `-3.76%`|
| 1587 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 4, 'f')|615.663`μs`|596.700`μs` `-3.08%`|592.506`μs` `-3.76%`|
| 1588 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 4, 2, 'f')|56.979`μs`|56.142`μs` `-1.47%`|54.846`μs` `-3.74%`|
| 1589 |bench_lib.Nan.time_nanmedian(200000, 0.1)|2.810`ms`|2.711`ms` `-3.53%`|2.706`ms` `-3.73%`|
| 1590 |bench_core.CorrConv.time_correlate(1000, 10000, 'same')|10.394`ms`|10.094`ms` `-2.89%`|10.007`ms` `-3.72%`|
| 1591 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'complex256')|51.902`μs`|50.675`μs` `-2.36%`|49.973`μs` `-3.72%`|
| 1592 |bench_function_base.Sort.time_sort('quick', 'int16', ('ordered',))|61.472`μs`|59.995`μs` `-2.40%`|59.202`μs` `-3.69%`|
| 1593 |bench_itemselection.PutMask.time_dense(False, 'longfloat')|4.810`μs`|4.743`μs` `-1.41%`|4.634`μs` `-3.67%`|
| 1594 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 4, 'f')|156.689`μs`|155.476`μs` `-0.77%`|150.943`μs` `-3.67%`|
| 1595 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 4, 'f')|525.129`μs`|523.119`μs` `-0.38%`|505.940`μs` `-3.65%`|
| 1596 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 2, 'd')|181.109`μs`|176.103`μs` `-2.76%`|174.509`μs` `-3.64%`|
| 1597 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint64'>, 2047])|316.976`μs`|313.091`μs` `-1.23%`|305.473`μs` `-3.63%`|
| 1598 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'longfloat')|13.503`μs`|13.310`μs` `-1.43%`|13.013`μs` `-3.63%`|
| 1599 |bench_function_base.Sort.time_argsort('quick', 'int64', ('reversed',))|98.620`μs`|96.075`μs` `-2.58%`|95.044`μs` `-3.63%`|
| 1600 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float64', 10)|15.679`μs`|15.344`μs` `-2.14%`|15.114`μs` `-3.61%`|
| 1601 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int8'>, 43)|9.497`μs`|9.315`μs` `-1.91%`|9.154`μs` `-3.60%`|
| 1602 |bench_core.Core.time_array_l|17.216`μs`|17.716`μs` `2.90%`|16.598`μs` `-3.59%`|
| 1603 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 2, 'f')|146.395`μs`|142.729`μs` `-2.50%`|141.224`μs` `-3.53%`|
| 1604 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 1, 'f')|44.938`μs`|44.208`μs` `-1.62%`|43.357`μs` `-3.52%`|
| 1605 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'complex64')|14.205`μs`|14.172`μs` `-0.23%`|13.709`μs` `-3.50%`|
| 1606 |bench_linalg.Linalg.time_op('det', 'complex128')|446.736`μs`|443.692`μs` `-0.68%`|431.150`μs` `-3.49%`|
| 1607 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'int16')|11.061`μs`|10.857`μs` `-1.85%`|10.676`μs` `-3.48%`|
| 1608 |bench_random.Randint.time_randint_slow|1.676`ms`|1.675`ms` `-0.03%`|1.617`ms` `-3.48%`|
| 1609 |bench_array_coercion.ArrayCoercionSmall.time_asarray(array([5]))|382.372`ns`|390.238`ns` `2.06%`|369.257`ns` `-3.43%`|
| 1610 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'float32')|10.613`μs`|10.841`μs` `2.15%`|10.250`μs` `-3.42%`|
| 1611 |bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), axis=0, dtype=None, out=array(0.)))|5.300`μs`|5.192`μs` `-2.04%`|5.120`μs` `-3.39%`|
| 1612 |bench_ufunc.UFunc.time_ufunc_types('fmax')|932.684`μs`|918.884`μs` `-1.48%`|901.175`μs` `-3.38%`|
| 1613 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 2, 'd')|108.495`μs`|105.601`μs` `-2.67%`|104.839`μs` `-3.37%`|
| 1614 |bench_core.Core.time_array_l1|2.705`μs`|2.634`μs` `-2.63%`|2.614`μs` `-3.37%`|
| 1615 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'int32')|10.855`μs`|10.564`μs` `-2.69%`|10.490`μs` `-3.37%`|
| 1616 |bench_ufunc.UFunc.time_ufunc_types('subtract')|877.670`μs`|849.258`μs` `-3.24%`|848.175`μs` `-3.36%`|
| 1617 |bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'numpy.int64'>)|1.436`ms`|1.418`ms` `-1.25%`|1.388`ms` `-3.31%`|
| 1618 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 1, 'f')|43.903`μs`|44.292`μs` `0.89%`|42.455`μs` `-3.30%`|
| 1619 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'int32')|14.223`μs`|14.220`μs` `-0.02%`|13.754`μs` `-3.29%`|
| 1620 |bench_indexing.ScalarIndexing.time_assign_cast(1)|52.232`μs`|51.606`μs` `-1.20%`|50.514`μs` `-3.29%`|
| 1621 |bench_lib.Nan.time_nanargmin(200000, 2.0)|1.304`ms`|1.278`ms` `-1.97%`|1.261`ms` `-3.28%`|
| 1622 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 4, 1, 'd')|78.317`μs`|78.578`μs` `0.33%`|75.756`μs` `-3.27%`|
| 1623 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'longfloat')|30.761`μs`|32.307`μs` `5.03%`|29.755`μs` `-3.27%`|
| 1624 |bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'str'>)|21.612`μs`|21.135`μs` `-2.21%`|20.908`μs` `-3.26%`|
| 1625 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 4, 4, 'f')|78.488`μs`|77.850`μs` `-0.81%`|75.937`μs` `-3.25%`|
| 1626 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 1, 'f')|35.091`μs`|34.333`μs` `-2.16%`|33.952`μs` `-3.24%`|
| 1627 |bench_itemselection.PutMask.time_sparse(False, 'longfloat')|4.033`μs`|4.234`μs` `4.99%`|3.902`μs` `-3.24%`|
| 1628 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'complex64')|14.135`μs`|14.074`μs` `-0.43%`|13.680`μs` `-3.22%`|
| 1629 |bench_reduce.AddReduceSeparate.time_reduce(0, 'float64')|487.947`μs`|500.027`μs` `2.48%`|472.275`μs` `-3.21%`|
| 1630 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'int32')|14.451`μs`|14.349`μs` `-0.70%`|13.988`μs` `-3.20%`|
| 1631 |bench_scalar.ScalarMath.time_power_of_two('float16')|69.595`μs`|68.445`μs` `-1.65%`|67.370`μs` `-3.20%`|
| 1632 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 2, 'f')|146.933`μs`|147.229`μs` `0.20%`|142.272`μs` `-3.17%`|
| 1633 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'int16')|5.188`μs`|5.308`μs` `2.31%`|5.024`μs` `-3.16%`|
| 1634 |bench_lib.Nan.time_nansum(200000, 50.0)|2.192`ms`|2.133`ms` `-2.69%`|2.123`ms` `-3.15%`|
| 1635 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'float32')|10.638`μs`|10.381`μs` `-2.41%`|10.303`μs` `-3.15%`|
| 1636 |bench_ufunc.CustomInplace.time_float_add|55.436`μs`|54.724`μs` `-1.28%`|53.701`μs` `-3.13%`|
| 1637 |bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), 0, None, array(0.)))|5.174`μs`|5.356`μs` `3.53%`|5.012`μs` `-3.12%`|
| 1638 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 4, 2, 'd')|103.776`μs`|101.119`μs` `-2.56%`|100.544`μs` `-3.11%`|
| 1639 |bench_records.Records.time_fromstring_formats_as_string|44.267`ms`|43.052`ms` `-2.75%`|42.893`ms` `-3.10%`|
| 1640 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray([1])|2.800`μs`|2.793`μs` `-0.23%`|2.713`μs` `-3.10%`|
| 1641 |bench_ufunc.UFunc.time_ufunc_types('logaddexp2')|643.512`μs`|629.153`μs` `-2.23%`|623.568`μs` `-3.10%`|
| 1642 |bench_ufunc.UFunc.time_ufunc_types('maximum')|902.184`μs`|876.675`μs` `-2.83%`|874.393`μs` `-3.08%`|
| 1643 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 1, 'f')|587.534`μs`|570.505`μs` `-2.90%`|569.453`μs` `-3.08%`|
| 1644 |bench_array_coercion.ArrayCoercionSmall.time_array_subok(range(0, 3))|5.787`μs`|5.687`μs` `-1.74%`|5.610`μs` `-3.07%`|
| 1645 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'int64')|9.711`μs`|9.597`μs` `-1.17%`|9.413`μs` `-3.07%`|
| 1646 |bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'bool'>)|72.135`μs`|70.575`μs` `-2.16%`|69.921`μs` `-3.07%`|
| 1647 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 4, 1, 'd')|81.667`μs`|83.636`μs` `2.41%`|79.165`μs` `-3.06%`|
| 1648 |bench_io.Copy.time_strided_assign('float64')|7.278`μs`|7.313`μs` `0.48%`|7.055`μs` `-3.06%`|
| 1649 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 4, 'f')|144.802`μs`|141.867`μs` `-2.03%`|140.380`μs` `-3.05%`|
| 1650 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 1, 4, 'd')|1.386`ms`|1.347`ms` `-2.82%`|1.344`ms` `-3.05%`|
| 1651 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'float32')|7.372`μs`|7.255`μs` `-1.60%`|7.150`μs` `-3.01%`|
| 1652 |bench_lib.Nan.time_nanprod(200, 90.0)|41.059`μs`|40.030`μs` `-2.51%`|39.825`μs` `-3.01%`|
| 1653 |bench_reduce.AnyAll.time_any_fast|6.009`μs`|5.879`μs` `-2.16%`|5.829`μs` `-3.00%`|
| 1654 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 4, 'd')|127.318`μs`|125.031`μs` `-1.80%`|123.516`μs` `-2.99%`|
| 1655 |bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'object'>)|416.815`μs`|404.812`μs` `-2.88%`|404.388`μs` `-2.98%`|
| 1656 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'float64')|13.380`μs`|13.494`μs` `0.85%`|12.982`μs` `-2.97%`|
| 1657 |bench_function_base.Sort.time_argsort('heap', 'int64', ('random',))|789.922`μs`|774.829`μs` `-1.91%`|766.436`μs` `-2.97%`|
| 1658 |bench_lib.Nan.time_nanargmin(200, 2.0)|54.628`μs`|53.548`μs` `-1.98%`|53.013`μs` `-2.96%`|
| 1659 |bench_core.Core.time_diagflat_l50_l50|79.744`μs`|78.344`μs` `-1.76%`|77.386`μs` `-2.96%`|
| 1660 |bench_lib.Nan.time_nanstd(200000, 50.0)|4.178`ms`|4.056`ms` `-2.92%`|4.054`ms` `-2.95%`|
| 1661 |bench_core.CorrConv.time_correlate(50, 10, 'same')|4.381`μs`|4.539`μs` `3.60%`|4.252`μs` `-2.95%`|
| 1662 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 1, 'f')|21.954`μs`|21.912`μs` `-0.19%`|21.308`μs` `-2.94%`|
| 1663 |bench_function_base.Sort.time_argsort('merge', 'int16', ('sorted_block', 10))|118.246`μs`|119.690`μs` `1.22%`|114.773`μs` `-2.94%`|
| 1664 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'int64')|19.911`μs`|19.503`μs` `-2.05%`|19.329`μs` `-2.92%`|
| 1665 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 4, 'f')|954.060`μs`|944.967`μs` `-0.95%`|926.217`μs` `-2.92%`|
| 1666 |bench_array_coercion.ArrayCoercionSmall.time_array_subok([1])|4.395`μs`|4.386`μs` `-0.21%`|4.267`μs` `-2.92%`|
| 1667 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 2, 'f')|51.161`μs`|51.145`μs` `-0.03%`|49.669`μs` `-2.92%`|
| 1668 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 1, 1, 'f')|141.363`μs`|138.551`μs` `-1.99%`|137.261`μs` `-2.90%`|
| 1669 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'int16')|8.081`μs`|8.495`μs` `5.12%`|7.847`μs` `-2.89%`|
| 1670 |bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype(range(0, 3))|5.784`μs`|5.699`μs` `-1.47%`|5.618`μs` `-2.88%`|
| 1671 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'complex64')|13.799`μs`|13.715`μs` `-0.61%`|13.402`μs` `-2.88%`|
| 1672 |bench_io.LoadtxtReadUint64Integers.time_read_uint64_neg_values(1000)|341.506`μs`|338.648`μs` `-0.84%`|331.686`μs` `-2.88%`|
| 1673 |bench_array_coercion.ArrayCoercionSmall.time_asarray([1])|2.803`μs`|2.779`μs` `-0.87%`|2.723`μs` `-2.88%`|
| 1674 |bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), out=array(0.)))|5.068`μs`|5.092`μs` `0.48%`|4.923`μs` `-2.87%`|
| 1675 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 1, 'd')|78.516`μs`|78.908`μs` `0.50%`|76.267`μs` `-2.86%`|
| 1676 |bench_function_base.Sort.time_sort('merge', 'int64', ('sorted_block', 10))|99.406`μs`|97.861`μs` `-1.55%`|96.565`μs` `-2.86%`|
| 1677 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 2, 'd')|91.129`μs`|90.280`μs` `-0.93%`|88.524`μs` `-2.86%`|
| 1678 |bench_core.CorrConv.time_convolve(50, 10, 'same')|10.140`μs`|10.376`μs` `2.33%`|9.852`μs` `-2.85%`|
| 1679 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 4, 'f')|49.674`μs`|48.928`μs` `-1.50%`|48.263`μs` `-2.84%`|
| 1680 |bench_function_base.Sort.time_sort('heap', 'int64', ('reversed',))|505.587`μs`|492.596`μs` `-2.57%`|491.255`μs` `-2.83%`|
| 1681 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'float64')|9.708`μs`|9.556`μs` `-1.56%`|9.433`μs` `-2.83%`|
| 1682 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 2, 'd')|65.790`μs`|64.860`μs` `-1.41%`|63.943`μs` `-2.81%`|
| 1683 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 2, 'f')|499.901`μs`|497.232`μs` `-0.53%`|485.914`μs` `-2.80%`|
| 1684 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 2, 'f')|38.996`μs`|38.418`μs` `-1.48%`|37.906`μs` `-2.79%`|
| 1685 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'float32')|9.694`μs`|9.749`μs` `0.57%`|9.424`μs` `-2.79%`|
| 1686 |bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'numpy.int64'>)|90.554`μs`|92.562`μs` `2.22%`|88.034`μs` `-2.78%`|
| 1687 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 1, 'f')|21.398`μs`|21.510`μs` `0.52%`|20.803`μs` `-2.78%`|
| 1688 |bench_ufunc.CustomInplace.time_double_add|65.348`μs`|63.828`μs` `-2.33%`|63.537`μs` `-2.77%`|
| 1689 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 4, 'f')|58.863`μs`|59.365`μs` `0.85%`|57.234`μs` `-2.77%`|
| 1690 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 2, 'd')|103.680`μs`|100.939`μs` `-2.64%`|100.810`μs` `-2.77%`|
| 1691 |bench_function_base.Sort.time_argsort('merge', 'int64', ('sorted_block', 10))|125.931`μs`|124.254`μs` `-1.33%`|122.446`μs` `-2.77%`|
| 1692 |bench_core.VarComplex.time_var(100000)|1.092`ms`|1.151`ms` `5.36%`|1.062`ms` `-2.77%`|
| 1693 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 4, 4, 'd')|244.219`μs`|239.679`μs` `-1.86%`|237.512`μs` `-2.75%`|
| 1694 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'int64')|13.071`μs`|14.382`μs` `10.03%`|12.713`μs` `-2.74%`|
| 1695 |bench_lib.Nan.time_nancumsum(200000, 0)|1.525`ms`|1.642`ms` `7.68%`|1.484`ms` `-2.74%`|
| 1696 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int8'>, 8)|9.491`μs`|9.400`μs` `-0.96%`|9.234`μs` `-2.71%`|
| 1697 |bench_shape_base.Block.time_no_lists(100)|394.612`μs`|385.581`μs` `-2.29%`|383.946`μs` `-2.70%`|
| 1698 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int32'>, -8)|14.513`μs`|14.287`μs` `-1.56%`|14.122`μs` `-2.69%`|
| 1699 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 2, 1, 'f')|143.208`μs`|140.670`μs` `-1.77%`|139.368`μs` `-2.68%`|
| 1700 |bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'numpy.int16'>)|3.597`μs`|3.554`μs` `-1.22%`|3.501`μs` `-2.68%`|
| 1701 |bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg(5)|2.282`μs`|2.308`μs` `1.14%`|2.221`μs` `-2.66%`|
| 1702 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 4, 'f')|2.076`ms`|2.067`ms` `-0.45%`|2.021`ms` `-2.66%`|
| 1703 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 1, 'd')|146.399`μs`|144.896`μs` `-1.03%`|142.521`μs` `-2.65%`|
| 1704 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 4, 'f')|150.626`μs`|163.548`μs` `8.58%`|146.662`μs` `-2.63%`|
| 1705 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 2, 'f')|49.019`μs`|48.967`μs` `-0.11%`|47.734`μs` `-2.62%`|
| 1706 |bench_random.Bounded.time_bounded('PCG64', [<class 'numpy.uint64'>, 1535])|315.425`μs`|314.457`μs` `-0.31%`|307.174`μs` `-2.62%`|
| 1707 |bench_function_base.Sort.time_argsort('heap', 'int64', ('sorted_block', 10))|644.919`μs`|651.569`μs` `1.03%`|628.065`μs` `-2.61%`|
| 1708 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 2, 'f')|141.826`μs`|140.670`μs` `-0.82%`|138.122`μs` `-2.61%`|
| 1709 |bench_indexing.IndexingSeparate.time_mmap_fancy_indexing|16.873`ms`|16.863`ms` `-0.06%`|16.433`ms` `-2.61%`|
| 1710 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 1, 'd')|40.478`μs`|40.017`μs` `-1.14%`|39.427`μs` `-2.60%`|
| 1711 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'int32')|13.873`μs`|13.759`μs` `-0.83%`|13.515`μs` `-2.58%`|
| 1712 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 1, 'd')|39.356`μs`|39.225`μs` `-0.33%`|38.350`μs` `-2.56%`|
| 1713 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 4, 'f')|59.220`μs`|58.186`μs` `-1.75%`|57.710`μs` `-2.55%`|
| 1714 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 2, 'd')|102.033`μs`|99.531`μs` `-2.45%`|99.433`μs` `-2.55%`|
| 1715 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int64', 100)|27.440`μs`|27.113`μs` `-1.19%`|26.745`μs` `-2.53%`|
| 1716 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 2, 'd')|1.243`ms`|1.217`ms` `-2.11%`|1.212`ms` `-2.53%`|
| 1717 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'complex128')|21.029`μs`|20.764`μs` `-1.26%`|20.499`μs` `-2.52%`|
| 1718 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'complex64')|19.209`μs`|19.154`μs` `-0.29%`|18.727`μs` `-2.51%`|
| 1719 |bench_lib.Nan.time_nansum(200000, 0)|1.090`ms`|1.074`ms` `-1.47%`|1.063`ms` `-2.50%`|
| 1720 |bench_function_base.Sort.time_sort('heap', 'int16', ('sorted_block', 100))|542.085`μs`|537.180`μs` `-0.90%`|528.655`μs` `-2.48%`|
| 1721 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'int32')|9.818`μs`|9.798`μs` `-0.21%`|9.577`μs` `-2.46%`|
| 1722 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 2, 'd')|155.180`μs`|171.008`μs` `10.20%`|151.366`μs` `-2.46%`|
| 1723 |bench_itemselection.PutMask.time_dense(False, 'int64')|4.425`μs`|4.350`μs` `-1.68%`|4.316`μs` `-2.46%`|
| 1724 |bench_lib.Nan.time_nanprod(200000, 90.0)|1.749`ms`|1.715`ms` `-1.95%`|1.706`ms` `-2.45%`|
| 1725 |bench_core.CorrConv.time_convolve(100000, 10, 'same')|266.595`μs`|262.860`μs` `-1.40%`|260.088`μs` `-2.44%`|
| 1726 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'float16')|8.908`μs`|8.783`μs` `-1.40%`|8.691`μs` `-2.44%`|
| 1727 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'float32')|13.731`μs`|13.848`μs` `0.85%`|13.398`μs` `-2.42%`|
| 1728 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'complex64')|18.510`μs`|18.080`μs` `-2.32%`|18.063`μs` `-2.42%`|
| 1729 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 1, 'd')|1.213`ms`|1.214`ms` `0.12%`|1.184`ms` `-2.41%`|
| 1730 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 1, 'f')|36.340`μs`|35.966`μs` `-1.03%`|35.463`μs` `-2.41%`|
| 1731 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'float16')|11.497`μs`|11.523`μs` `0.23%`|11.220`μs` `-2.41%`|
| 1732 |bench_io.Copy.time_memcpy('float64')|8.935`μs`|8.809`μs` `-1.41%`|8.720`μs` `-2.41%`|
| 1733 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 4, 'f')|96.931`μs`|94.981`μs` `-2.01%`|94.610`μs` `-2.39%`|
| 1734 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 1, 'd')|2.318`ms`|2.296`ms` `-0.95%`|2.263`ms` `-2.39%`|
| 1735 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'float16')|5.413`μs`|5.598`μs` `3.42%`|5.284`μs` `-2.38%`|
| 1736 |bench_function_base.Sort.time_argsort('merge', 'float64', ('sorted_block', 10))|170.916`μs`|169.330`μs` `-0.93%`|166.854`μs` `-2.38%`|
| 1737 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'raise', 'float64')|14.252`μs`|14.008`μs` `-1.71%`|13.913`μs` `-2.38%`|
| 1738 |bench_core.Core.time_triu_indices_500|1.640`ms`|1.605`ms` `-2.14%`|1.601`ms` `-2.37%`|
| 1739 |bench_itemselection.PutMask.time_sparse(False, 'float16')|4.037`μs`|4.019`μs` `-0.44%`|3.941`μs` `-2.37%`|
| 1740 |bench_core.CorrConv.time_convolve(1000, 10000, 'valid')|9.520`ms`|9.387`ms` `-1.40%`|9.296`ms` `-2.36%`|
| 1741 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 2, 'f')|586.812`μs`|580.644`μs` `-1.05%`|573.084`μs` `-2.34%`|
| 1742 |bench_core.CountNonzero.time_count_nonzero(1, 10000, <class 'object'>)|206.787`μs`|206.776`μs` `-0.01%`|201.954`μs` `-2.34%`|
| 1743 |bench_lib.Nan.time_nanargmax(200, 50.0)|54.957`μs`|53.934`μs` `-1.86%`|53.675`μs` `-2.33%`|
| 1744 |bench_ufunc.UFunc.time_ufunc_types('sqrt')|1.769`ms`|1.751`ms` `-1.00%`|1.728`ms` `-2.33%`|
| 1745 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'float64')|13.973`μs`|13.734`μs` `-1.71%`|13.647`μs` `-2.33%`|
| 1746 |bench_ufunc.UFunc.time_ufunc_types('log')|3.332`ms`|3.262`ms` `-2.08%`|3.254`ms` `-2.33%`|
| 1747 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'int64')|13.906`μs`|13.934`μs` `0.20%`|13.584`μs` `-2.32%`|
| 1748 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 1, 'f')|1.202`ms`|1.194`ms` `-0.72%`|1.174`ms` `-2.31%`|
| 1749 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 4, 'd')|122.711`μs`|122.665`μs` `-0.04%`|119.875`μs` `-2.31%`|
| 1750 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'numpy.int8'>)|19.597`μs`|19.455`μs` `-0.72%`|19.148`μs` `-2.29%`|
| 1751 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 4, 4, 'f')|1.806`ms`|1.777`ms` `-1.58%`|1.765`ms` `-2.29%`|
| 1752 |bench_core.CorrConv.time_convolve(1000, 100, 'same')|98.400`μs`|97.596`μs` `-0.82%`|96.156`μs` `-2.28%`|
| 1753 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 1, 'd')|147.200`μs`|144.703`μs` `-1.70%`|143.846`μs` `-2.28%`|
| 1754 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 4, 'f')|64.972`μs`|65.998`μs` `1.58%`|63.492`μs` `-2.28%`|
| 1755 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'bool'>)|15.369`μs`|15.448`μs` `0.51%`|15.019`μs` `-2.28%`|
| 1756 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 4, 'd')|1.191`ms`|1.231`ms` `3.38%`|1.164`ms` `-2.27%`|
| 1757 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'complex128')|30.719`μs`|30.196`μs` `-1.70%`|30.023`μs` `-2.26%`|
| 1758 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'complex64')|13.145`μs`|13.065`μs` `-0.61%`|12.847`μs` `-2.26%`|
| 1759 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 4, 'd')|109.011`μs`|107.753`μs` `-1.15%`|106.558`μs` `-2.25%`|
| 1760 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 2, 'f')|107.358`μs`|106.424`μs` `-0.87%`|104.945`μs` `-2.25%`|
| 1761 |bench_lib.Nan.time_nancumprod(200000, 90.0)|2.028`ms`|2.083`ms` `2.74%`|1.982`ms` `-2.24%`|
| 1762 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 4, 'd')|1.568`ms`|1.540`ms` `-1.85%`|1.533`ms` `-2.24%`|
| 1763 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 2, 'd')|819.730`μs`|812.508`μs` `-0.88%`|801.365`μs` `-2.24%`|
| 1764 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 1, 'd')|2.247`ms`|2.289`ms` `1.89%`|2.196`ms` `-2.24%`|
| 1765 |bench_indexing.Indexing.time_op('indexes_rand_', ':,I', '=1')|415.986`μs`|432.927`μs` `4.07%`|406.696`μs` `-2.23%`|
| 1766 |bench_ufunc.Broadcast.time_broadcast|9.939`ms`|9.767`ms` `-1.74%`|9.718`ms` `-2.22%`|
| 1767 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 1, 'f')|46.442`μs`|48.696`μs` `4.85%`|45.411`μs` `-2.22%`|
| 1768 |bench_io.LoadtxtCSVComments.time_comment_loadtxt_csv(10000)|3.032`ms`|2.984`ms` `-1.60%`|2.965`ms` `-2.21%`|
| 1769 |bench_core.Core.time_array_1|735.511`ns`|722.455`ns` `-1.78%`|719.348`ns` `-2.20%`|
| 1770 |bench_function_base.Sort.time_sort('merge', 'float64', ('sorted_block', 10))|139.003`μs`|138.564`μs` `-0.32%`|135.956`μs` `-2.19%`|
| 1771 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'float64')|18.408`μs`|18.381`μs` `-0.14%`|18.005`μs` `-2.19%`|
| 1772 |bench_indexing.Indexing.time_op('indexes_', 'I', '')|813.746`μs`|804.392`μs` `-1.15%`|795.969`μs` `-2.18%`|
| 1773 |bench_lib.Nan.time_nanpercentile(200, 0.1)|281.339`μs`|276.365`μs` `-1.77%`|275.208`μs` `-2.18%`|
| 1774 |bench_reduce.AddReduceSeparate.time_reduce(0, 'complex64')|815.438`μs`|815.662`μs` `0.03%`|797.700`μs` `-2.18%`|
| 1775 |bench_core.Core.time_array_float_l1000|363.067`μs`|356.969`μs` `-1.68%`|355.176`μs` `-2.17%`|
| 1776 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'complex256')|21.594`μs`|21.364`μs` `-1.07%`|21.125`μs` `-2.17%`|
| 1777 |bench_itemselection.PutMask.time_sparse(True, 'complex128')|3.624`μs`|3.583`μs` `-1.13%`|3.545`μs` `-2.17%`|
| 1778 |bench_core.Core.time_diagflat_l100|72.345`μs`|72.329`μs` `-0.02%`|70.781`μs` `-2.16%`|
| 1779 |bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint32', (4, 4))|1.972`ms`|1.977`ms` `0.24%`|1.930`ms` `-2.16%`|
| 1780 |bench_lib.Nan.time_nanprod(200000, 2.0)|1.337`ms`|1.353`ms` `1.20%`|1.308`ms` `-2.16%`|
| 1781 |bench_function_base.Sort.time_sort('heap', 'int64', ('sorted_block', 10))|621.035`μs`|620.300`μs` `-0.12%`|607.653`μs` `-2.15%`|
| 1782 |bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'numpy.int64'>)|10.722`μs`|10.959`μs` `2.21%`|10.492`μs` `-2.15%`|
| 1783 |bench_ufunc.UFunc.time_ufunc_types('radians')|510.910`μs`|504.605`μs` `-1.23%`|499.914`μs` `-2.15%`|
| 1784 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 1, 'd')|897.993`μs`|891.008`μs` `-0.78%`|878.675`μs` `-2.15%`|
| 1785 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint64'>, 95])|343.185`μs`|338.446`μs` `-1.38%`|335.825`μs` `-2.14%`|
| 1786 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 1, 'f')|141.005`μs`|141.176`μs` `0.12%`|137.982`μs` `-2.14%`|
| 1787 |bench_function_base.Histogram1D.time_full_coverage|3.615`ms`|3.567`ms` `-1.34%`|3.538`ms` `-2.14%`|
| 1788 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 4, 'f')|459.363`μs`|459.838`μs` `0.10%`|449.546`μs` `-2.14%`|
| 1789 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 1, 'f')|143.069`μs`|141.085`μs` `-1.39%`|140.015`μs` `-2.13%`|
| 1790 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 4, 'f')|59.551`μs`|58.738`μs` `-1.37%`|58.285`μs` `-2.13%`|
| 1791 |bench_lib.Nan.time_nanmedian(200000, 50.0)|4.909`ms`|4.845`ms` `-1.30%`|4.805`ms` `-2.12%`|
| 1792 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 1, 'f')|1.104`ms`|1.094`ms` `-0.92%`|1.080`ms` `-2.12%`|
| 1793 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 2, 2, 'd')|146.025`μs`|149.158`μs` `2.15%`|142.933`μs` `-2.12%`|
| 1794 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'complex128')|30.296`μs`|29.837`μs` `-1.51%`|29.655`μs` `-2.12%`|
| 1795 |bench_scalar.ScalarMath.time_abs('float32')|1.065`μs`|1.052`μs` `-1.17%`|1.043`μs` `-2.10%`|
| 1796 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 2, 'd')|64.161`μs`|63.573`μs` `-0.92%`|62.813`μs` `-2.10%`|
| 1797 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 4, 'f')|77.818`μs`|76.761`μs` `-1.36%`|76.186`μs` `-2.10%`|
| 1798 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 1, 'd')|833.724`μs`|833.585`μs` `-0.02%`|816.277`μs` `-2.09%`|
| 1799 |bench_core.Temporaries.time_mid|164.144`μs`|170.225`μs` `3.71%`|160.735`μs` `-2.08%`|
| 1800 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int16'>, -8)|10.350`μs`|10.423`μs` `0.70%`|10.135`μs` `-2.08%`|
| 1801 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 4, 4, 'f')|1.076`ms`|1.062`ms` `-1.26%`|1.053`ms` `-2.07%`|
| 1802 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 2, 'd')|1.248`ms`|1.285`ms` `3.03%`|1.222`ms` `-2.07%`|
| 1803 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'int32')|7.296`μs`|7.422`μs` `1.72%`|7.145`μs` `-2.06%`|
| 1804 |bench_itemselection.PutMask.time_dense(False, 'complex64')|4.448`μs`|4.541`μs` `2.10%`|4.356`μs` `-2.06%`|
| 1805 |bench_function_base.Sort.time_argsort('merge', 'int64', ('random',))|535.510`μs`|529.980`μs` `-1.03%`|524.505`μs` `-2.06%`|
| 1806 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 1, 'f')|25.108`μs`|24.706`μs` `-1.60%`|24.596`μs` `-2.04%`|
| 1807 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray(array([5]))|383.281`ns`|394.425`ns` `2.91%`|375.491`ns` `-2.03%`|
| 1808 |bench_ufunc.UFunc.time_ufunc_types('remainder')|949.790`μs`|955.282`μs` `0.58%`|930.600`μs` `-2.02%`|
| 1809 |bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.])))|5.552`μs`|5.495`μs` `-1.02%`|5.440`μs` `-2.02%`|
| 1810 |bench_indexing.ScalarIndexing.time_index(0)|16.627`μs`|16.535`μs` `-0.55%`|16.292`μs` `-2.01%`|
| 1811 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 4, 'f')|58.919`μs`|58.129`μs` `-1.34%`|57.736`μs` `-2.01%`|
| 1812 |bench_io.LoadtxtReadUint64Integers.time_read_uint64(1000)|339.540`μs`|337.406`μs` `-0.63%`|332.753`μs` `-2.00%`|
| 1813 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'int64')|18.687`μs`|18.652`μs` `-0.19%`|18.314`μs` `-2.00%`|
| 1814 |bench_ufunc.UFunc.time_ufunc_types('lcm')|262.219`μs`|259.615`μs` `-0.99%`|256.990`μs` `-1.99%`|
| 1815 |bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'bool'>)|4.119`μs`|4.106`μs` `-0.31%`|4.037`μs` `-1.99%`|
| 1816 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 2, 'f')|958.155`μs`|1.031`ms` `7.56%`|939.176`μs` `-1.98%`|
| 1817 |bench_lib.Nan.time_nanargmin(200000, 0.1)|1.212`ms`|1.191`ms` `-1.77%`|1.188`ms` `-1.98%`|
| 1818 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 4, 'f')|918.786`μs`|913.384`μs` `-0.59%`|900.624`μs` `-1.98%`|
| 1819 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('complex128', 10)|15.434`μs`|15.214`μs` `-1.43%`|15.129`μs` `-1.97%`|
| 1820 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'longfloat')|29.888`μs`|29.537`μs` `-1.18%`|29.299`μs` `-1.97%`|
| 1821 |bench_core.Core.time_array_float64_l1000|190.586`μs`|196.868`μs` `3.30%`|186.856`μs` `-1.96%`|
| 1822 |bench_reduce.AddReduceSeparate.time_reduce(1, 'int32')|765.800`μs`|757.578`μs` `-1.07%`|750.828`μs` `-1.96%`|
| 1823 |bench_function_base.Sort.time_argsort('heap', 'int16', ('sorted_block', 10))|720.660`μs`|709.607`μs` `-1.53%`|706.607`μs` `-1.95%`|
| 1824 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 4, 'd')|2.931`ms`|2.909`ms` `-0.75%`|2.874`ms` `-1.94%`|
| 1825 |bench_ufunc.UFunc.time_ufunc_types('degrees')|509.234`μs`|502.868`μs` `-1.25%`|499.391`μs` `-1.93%`|
| 1826 |bench_ufunc.UFunc.time_ufunc_types('right_shift')|111.839`μs`|122.615`μs` `9.64%`|109.684`μs` `-1.93%`|
| 1827 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype([1])|4.384`μs`|4.412`μs` `0.64%`|4.300`μs` `-1.92%`|
| 1828 |bench_ufunc.CustomInplace.time_double_add_temp|312.506`μs`|322.253`μs` `3.12%`|306.503`μs` `-1.92%`|
| 1829 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'numpy.int8'>)|61.538`μs`|61.124`μs` `-0.67%`|60.359`μs` `-1.92%`|
| 1830 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 2, 'f')|596.312`μs`|594.450`μs` `-0.31%`|584.927`μs` `-1.91%`|
| 1831 |bench_core.CorrConv.time_convolve(50, 10000, 'full')|416.381`μs`|417.177`μs` `0.19%`|408.446`μs` `-1.91%`|
| 1832 |bench_shape_base.Block.time_no_lists(1)|28.073`μs`|31.027`μs` `10.52%`|27.539`μs` `-1.90%`|
| 1833 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 4, 'f')|901.227`μs`|903.842`μs` `0.29%`|884.085`μs` `-1.90%`|
| 1834 |bench_lib.Nan.time_nanquantile(200000, 90.0)|3.622`ms`|3.619`ms` `-0.10%`|3.554`ms` `-1.90%`|
| 1835 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 4, 'f')|2.351`ms`|2.336`ms` `-0.63%`|2.306`ms` `-1.90%`|
| 1836 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 4, 'f')|63.888`μs`|64.155`μs` `0.42%`|62.677`μs` `-1.89%`|
| 1837 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 4, 'd')|234.818`μs`|272.313`μs` `15.97%`|230.374`μs` `-1.89%`|
| 1838 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'complex128')|21.392`μs`|21.224`μs` `-0.79%`|20.988`μs` `-1.89%`|
| 1839 |bench_ufunc.UFunc.time_ufunc_types('negative')|705.713`μs`|697.173`μs` `-1.21%`|692.440`μs` `-1.88%`|
| 1840 |bench_lib.Nan.time_nanvar(200, 50.0)|161.389`μs`|159.194`μs` `-1.36%`|158.362`μs` `-1.88%`|
| 1841 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'deg2rad'>, 4, 1, 'f')|144.989`μs`|144.255`μs` `-0.51%`|142.271`μs` `-1.87%`|
| 1842 |bench_lib.Nan.time_nanargmax(200000, 90.0)|1.594`ms`|1.595`ms` `0.02%`|1.565`ms` `-1.87%`|
| 1843 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 2, 'f')|47.244`μs`|46.781`μs` `-0.98%`|46.361`μs` `-1.87%`|
| 1844 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'int64')|9.692`μs`|10.390`μs` `7.21%`|9.511`μs` `-1.87%`|
| 1845 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 2, 2, 'd')|2.729`ms`|2.748`ms` `0.70%`|2.678`ms` `-1.86%`|
| 1846 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'float64')|13.427`μs`|13.447`μs` `0.15%`|13.180`μs` `-1.84%`|
| 1847 |bench_function_base.Sort.time_sort_worst|75.535`ms`|74.993`ms` `-0.72%`|74.144`ms` `-1.84%`|
| 1848 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 4, 4, 'f')|78.733`μs`|77.539`μs` `-1.52%`|77.293`μs` `-1.83%`|
| 1849 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 2, 'd')|75.150`μs`|75.153`μs` `0.00%`|73.781`μs` `-1.82%`|
| 1850 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 2, 'f')|42.042`μs`|41.901`μs` `-0.34%`|41.278`μs` `-1.82%`|
| 1851 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'int16')|11.271`μs`|11.881`μs` `5.41%`|11.067`μs` `-1.82%`|
| 1852 |bench_core.CorrConv.time_correlate(50, 10000, 'valid')|437.858`μs`|434.275`μs` `-0.82%`|429.921`μs` `-1.81%`|
| 1853 |bench_linalg.Linalg.time_op('norm', 'longfloat')|122.962`μs`|126.496`μs` `2.87%`|120.734`μs` `-1.81%`|
| 1854 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 4, 1, 'f')|144.033`μs`|144.036`μs` `0.00%`|141.425`μs` `-1.81%`|
| 1855 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'float16')|7.362`μs`|7.635`μs` `3.71%`|7.229`μs` `-1.81%`|
| 1856 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 2, 'f')|1.759`ms`|1.748`ms` `-0.64%`|1.727`ms` `-1.80%`|
| 1857 |bench_import.Import.time_linalg|118.607`ms`|117.899`ms` `-0.60%`|116.471`ms` `-1.80%`|
| 1858 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 2, 2, 'd')|49.919`μs`|49.720`μs` `-0.40%`|49.022`μs` `-1.80%`|
| 1859 |bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'object'>)|5.815`μs`|5.846`μs` `0.53%`|5.711`μs` `-1.80%`|
| 1860 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 2, 'f')|52.751`μs`|61.865`μs` `17.28%`|51.804`μs` `-1.79%`|
| 1861 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('bool'), 3000)|12.385`ms`|12.302`ms` `-0.67%`|12.163`ms` `-1.79%`|
| 1862 |bench_indexing.ScalarIndexing.time_assign_cast(2)|61.429`μs`|61.392`μs` `-0.06%`|60.330`μs` `-1.79%`|
| 1863 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 2, 'd')|1.498`ms`|1.552`ms` `3.62%`|1.472`ms` `-1.78%`|
| 1864 |bench_shape_base.Block2D.time_block2d((128, 128), 'uint16', (4, 4))|189.153`μs`|191.747`μs` `1.37%`|185.793`μs` `-1.78%`|
| 1865 |bench_indexing.Indexing.time_op('indexes_', ':,I', '')|1.009`ms`|1.002`ms` `-0.73%`|991.009`μs` `-1.77%`|
| 1866 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 1, 'f')|584.353`μs`|575.866`μs` `-1.45%`|574.005`μs` `-1.77%`|
| 1867 |bench_function_base.Sort.time_argsort('quick', 'int16', ('random',))|473.757`μs`|478.959`μs` `1.10%`|465.413`μs` `-1.76%`|
| 1868 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 4, 4, 'f')|77.911`μs`|77.443`μs` `-0.60%`|76.541`μs` `-1.76%`|
| 1869 |bench_lib.Nan.time_nanmedian(200, 0)|86.041`μs`|85.158`μs` `-1.03%`|84.529`μs` `-1.76%`|
| 1870 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint32'>, 43)|14.893`μs`|14.755`μs` `-0.92%`|14.634`μs` `-1.74%`|
| 1871 |bench_function_base.Sort.time_argsort('quick', 'int16', ('ordered',))|58.194`μs`|58.855`μs` `1.13%`|57.184`μs` `-1.74%`|
| 1872 |bench_ufunc.ArgParsingReduce.time_add_reduce_arg_parsing((array([0., 1.]), 0, None))|5.658`μs`|5.721`μs` `1.10%`|5.560`μs` `-1.73%`|
| 1873 |bench_shape_base.Block.time_3d(100, 'copy')|180.835`ms`|180.860`ms` `0.01%`|177.704`ms` `-1.73%`|
| 1874 |bench_ufunc.CustomScalar.time_divide_scalar2(<class 'numpy.float32'>)|12.905`μs`|12.818`μs` `-0.68%`|12.683`μs` `-1.72%`|
| 1875 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 1, 'd')|38.382`μs`|37.770`μs` `-1.59%`|37.720`μs` `-1.72%`|
| 1876 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 1, 'f')|47.084`μs`|46.694`μs` `-0.83%`|46.273`μs` `-1.72%`|
| 1877 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 4, 'f')|66.554`μs`|66.663`μs` `0.16%`|65.410`μs` `-1.72%`|
| 1878 |bench_lib.Nan.time_nanquantile(200000, 50.0)|5.500`ms`|5.461`ms` `-0.70%`|5.405`ms` `-1.72%`|
| 1879 |bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'str'>)|30.428`μs`|30.677`μs` `0.82%`|29.907`μs` `-1.71%`|
| 1880 |bench_array_coercion.ArrayCoercionSmall.time_array_dtype_not_kwargs([1])|3.236`μs`|3.448`μs` `6.56%`|3.181`μs` `-1.71%`|
| 1881 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 1, 4, 'd')|2.020`ms`|2.014`ms` `-0.32%`|1.986`ms` `-1.70%`|
| 1882 |bench_shape_base.Block2D.time_block2d((32, 32), 'uint32', (4, 4))|136.719`μs`|135.501`μs` `-0.89%`|134.389`μs` `-1.70%`|
| 1883 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 4, 'd')|109.830`μs`|108.692`μs` `-1.04%`|107.960`μs` `-1.70%`|
| 1884 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 2, 'f')|46.788`μs`|53.773`μs` `14.93%`|45.994`μs` `-1.70%`|
| 1885 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 2, 2, 'f')|472.592`μs`|465.088`μs` `-1.59%`|464.613`μs` `-1.69%`|
| 1886 |bench_core.Core.time_array_l_view|634.043`μs`|628.256`μs` `-0.91%`|623.350`μs` `-1.69%`|
| 1887 |bench_lib.Nan.time_nanmean(200000, 50.0)|2.529`ms`|2.499`ms` `-1.18%`|2.487`ms` `-1.69%`|
| 1888 |bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'numpy.int32'>)|1.707`μs`|1.704`μs` `-0.20%`|1.679`μs` `-1.68%`|
| 1889 |bench_function_base.Sort.time_sort('merge', 'int64', ('sorted_block', 1000))|39.293`μs`|39.497`μs` `0.52%`|38.633`μs` `-1.68%`|
| 1890 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 4, 2, 'f')|475.310`μs`|478.095`μs` `0.59%`|467.396`μs` `-1.67%`|
| 1891 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 1, 'd')|1.677`ms`|1.661`ms` `-0.94%`|1.649`ms` `-1.66%`|
| 1892 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'wrap', 'longfloat')|20.904`μs`|21.870`μs` `4.62%`|20.560`μs` `-1.65%`|
| 1893 |bench_linalg.Einsum.time_einsum_outer(<class 'numpy.float64'>)|16.755`ms`|16.724`ms` `-0.19%`|16.479`ms` `-1.65%`|
| 1894 |bench_indexing.ScalarIndexing.time_index(1)|27.091`μs`|27.071`μs` `-0.07%`|26.647`μs` `-1.64%`|
| 1895 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 2, 1, 'f')|2.169`ms`|2.137`ms` `-1.48%`|2.133`ms` `-1.64%`|
| 1896 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sinh'>, 1, 2, 'f')|1.732`ms`|1.725`ms` `-0.40%`|1.704`ms` `-1.63%`|
| 1897 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 4, 1, 'f')|913.268`μs`|913.842`μs` `0.06%`|898.425`μs` `-1.63%`|
| 1898 |bench_ufunc.CustomScalar.time_less_than_scalar2(<class 'numpy.float64'>)|12.692`μs`|12.898`μs` `1.62%`|12.487`μs` `-1.62%`|
| 1899 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int32'>, -43)|14.445`μs`|18.507`μs` `28.12%`|14.212`μs` `-1.62%`|
| 1900 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'numpy.int16'>)|20.337`μs`|20.629`μs` `1.44%`|20.008`μs` `-1.62%`|
| 1901 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 2, 'f')|369.392`μs`|372.090`μs` `0.73%`|363.437`μs` `-1.61%`|
| 1902 |bench_itemselection.PutMask.time_sparse(True, 'float32')|3.569`μs`|3.521`μs` `-1.35%`|3.511`μs` `-1.61%`|
| 1903 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 1, 2, 'f')|53.598`μs`|56.511`μs` `5.43%`|52.737`μs` `-1.61%`|
| 1904 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 2, 'f')|905.559`μs`|892.217`μs` `-1.47%`|891.008`μs` `-1.61%`|
| 1905 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 4, 1, 'f')|142.183`μs`|142.553`μs` `0.26%`|139.901`μs` `-1.60%`|
| 1906 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 2, 1, 'f')|35.324`μs`|35.231`μs` `-0.26%`|34.758`μs` `-1.60%`|
| 1907 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'complex64')|9.775`μs`|9.901`μs` `1.29%`|9.618`μs` `-1.60%`|
| 1908 |bench_function_base.Sort.time_argsort('merge', 'int64', ('uniform',))|14.961`μs`|14.952`μs` `-0.06%`|14.722`μs` `-1.59%`|
| 1909 |bench_linalg.Einsum.time_einsum_outer(<class 'numpy.float32'>)|8.805`ms`|8.679`ms` `-1.44%`|8.665`ms` `-1.59%`|
| 1910 |bench_io.Copy.time_memcpy_large_out_of_place('int16')|1.883`ms`|1.869`ms` `-0.73%`|1.853`ms` `-1.59%`|
| 1911 |bench_random.Bounded.time_bounded('SFC64', [<class 'numpy.uint8'>, 95])|910.017`μs`|915.175`μs` `0.57%`|895.592`μs` `-1.59%`|
| 1912 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 2, 4, 'f')|456.925`μs`|454.344`μs` `-0.56%`|449.724`μs` `-1.58%`|
| 1913 |bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'numpy.int8'>)|44.249`μs`|44.411`μs` `0.37%`|43.552`μs` `-1.58%`|
| 1914 |bench_random.RNG.time_raw('SFC64')|740.514`μs`|745.436`μs` `0.66%`|728.971`μs` `-1.56%`|
| 1915 |bench_core.CorrConv.time_convolve(50, 10, 'full')|10.016`μs`|10.320`μs` `3.04%`|9.860`μs` `-1.56%`|
| 1916 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 4, 'd')|122.941`μs`|124.669`μs` `1.41%`|121.027`μs` `-1.56%`|
| 1917 |bench_function_base.Sort.time_sort('quick', 'int16', ('sorted_block', 10))|338.448`μs`|339.403`μs` `0.28%`|333.261`μs` `-1.53%`|
| 1918 |bench_ufunc.CustomScalar.time_divide_scalar2(<class 'numpy.float64'>)|20.735`μs`|20.524`μs` `-1.02%`|20.417`μs` `-1.53%`|
| 1919 |bench_function_base.Sort.time_sort('merge', 'int16', ('reversed',))|38.108`μs`|38.448`μs` `0.89%`|37.527`μs` `-1.52%`|
| 1920 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 2, 'd')|74.602`μs`|73.809`μs` `-1.06%`|73.468`μs` `-1.52%`|
| 1921 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int8'>, -8)|9.373`μs`|9.271`μs` `-1.09%`|9.231`μs` `-1.52%`|
| 1922 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 1, 1, 'f')|21.332`μs`|21.168`μs` `-0.77%`|21.009`μs` `-1.52%`|
| 1923 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 4, 'f')|59.409`μs`|60.010`μs` `1.01%`|58.511`μs` `-1.51%`|
| 1924 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'float64')|13.736`μs`|15.578`μs` `13.41%`|13.529`μs` `-1.51%`|
| 1925 |bench_indexing.Indexing.time_op('indexes_rand_', ':,I', '')|1.055`ms`|1.052`ms` `-0.21%`|1.039`ms` `-1.51%`|
| 1926 |bench_lib.Nan.time_nanprod(200, 2.0)|35.979`μs`|36.588`μs` `1.69%`|35.438`μs` `-1.50%`|
| 1927 |bench_itemselection.Take.time_contiguous((1000, 3), 'wrap', 'float32')|14.097`μs`|14.103`μs` `0.04%`|13.885`μs` `-1.50%`|
| 1928 |bench_ma.Concatenate.time_it('masked', 2000)|63.107`ms`|64.444`ms` `2.12%`|62.160`ms` `-1.50%`|
| 1929 |bench_reduce.AddReduceSeparate.time_reduce(0, 'float16')|11.203`ms`|11.159`ms` `-0.39%`|11.035`ms` `-1.50%`|
| 1930 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int64', 100000)|14.854`ms`|15.365`ms` `3.44%`|14.634`ms` `-1.49%`|
| 1931 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 2, 'f')|56.443`μs`|55.773`μs` `-1.19%`|55.605`μs` `-1.48%`|
| 1932 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 2, 'd')|1.063`ms`|1.121`ms` `5.43%`|1.048`ms` `-1.48%`|
| 1933 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 2, 'f')|47.849`μs`|47.382`μs` `-0.98%`|47.140`μs` `-1.48%`|
| 1934 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 1, 'd')|878.701`μs`|879.008`μs` `0.04%`|865.854`μs` `-1.46%`|
| 1935 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'float64')|9.811`μs`|9.716`μs` `-0.97%`|9.668`μs` `-1.46%`|
| 1936 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'int16')|7.247`μs`|7.395`μs` `2.05%`|7.141`μs` `-1.46%`|
| 1937 |bench_function_base.Sort.time_argsort('quick', 'int64', ('sorted_block', 10))|440.475`μs`|440.504`μs` `0.01%`|434.150`μs` `-1.44%`|
| 1938 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 1, 'f')|1.734`ms`|1.724`ms` `-0.55%`|1.709`ms` `-1.43%`|
| 1939 |bench_trim_zeros.TrimZeros.time_trim_zeros(dtype('int64'), 300000)|4.425`s`|4.406`s` `-0.42%`|4.361`s` `-1.43%`|
| 1940 |bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'numpy.int8'>)|3.397`μs`|3.380`μs` `-0.49%`|3.348`μs` `-1.42%`|
| 1941 |bench_core.Core.time_array_l100|33.988`μs`|34.156`μs` `0.49%`|33.505`μs` `-1.42%`|
| 1942 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray(5)|901.753`ns`|894.794`ns` `-0.77%`|888.954`ns` `-1.42%`|
| 1943 |bench_scalar.ScalarMath.time_addition_pyint('float16')|14.225`μs`|14.437`μs` `1.49%`|14.023`μs` `-1.42%`|
| 1944 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 1, 'f')|21.661`μs`|21.785`μs` `0.57%`|21.354`μs` `-1.42%`|
| 1945 |bench_indexing.Indexing.time_op('indexes_', 'np.ix_(I, I)', '=1')|1.587`ms`|1.570`ms` `-1.12%`|1.565`ms` `-1.41%`|
| 1946 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 2, 'f')|1.114`ms`|1.102`ms` `-1.05%`|1.098`ms` `-1.41%`|
| 1947 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 4, 'f')|1.808`ms`|1.800`ms` `-0.45%`|1.782`ms` `-1.40%`|
| 1948 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 2, 'f')|869.785`μs`|862.354`μs` `-0.85%`|857.662`μs` `-1.39%`|
| 1949 |bench_core.CorrConv.time_convolve(100000, 10000, 'same')|1.031`s`|1.035`s` `0.31%`|1.017`s` `-1.39%`|
| 1950 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 1, 'd')|1.006`ms`|1.005`ms` `-0.02%`|991.691`μs` `-1.38%`|
| 1951 |bench_core.Core.time_diag_l100|89.223`μs`|90.724`μs` `1.68%`|87.997`μs` `-1.37%`|
| 1952 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 1, 'f')|1.997`ms`|2.035`ms` `1.89%`|1.969`ms` `-1.37%`|
| 1953 |bench_lib.Nan.time_nancumsum(200, 2.0)|30.909`μs`|30.615`μs` `-0.95%`|30.485`μs` `-1.37%`|
| 1954 |bench_function_base.Sort.time_sort('quick', 'int16', ('sorted_block', 1000))|255.795`μs`|264.563`μs` `3.43%`|252.286`μs` `-1.37%`|
| 1955 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'complex256')|50.812`μs`|52.802`μs` `3.92%`|50.117`μs` `-1.37%`|
| 1956 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 2, 4, 'd')|1.274`ms`|1.315`ms` `3.23%`|1.256`ms` `-1.36%`|
| 1957 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float32', 100000)|28.210`ms`|28.102`ms` `-0.38%`|27.825`ms` `-1.36%`|
| 1958 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 4, 'd')|1.141`ms`|1.211`ms` `6.17%`|1.125`ms` `-1.36%`|
| 1959 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 2, 'f')|143.112`μs`|141.258`μs` `-1.30%`|141.183`μs` `-1.35%`|
| 1960 |bench_function_base.Histogram1D.time_fine_binning|3.787`ms`|3.787`ms` `-0.00%`|3.736`ms` `-1.34%`|
| 1961 |bench_array_coercion.ArrayCoercionSmall.time_asanyarray_dtype(1)|2.508`μs`|2.544`μs` `1.45%`|2.475`μs` `-1.32%`|
| 1962 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 1, 1, 'f')|1.022`ms`|1.021`ms` `-0.10%`|1.009`ms` `-1.32%`|
| 1963 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 1, 4, 'd')|1.263`ms`|1.257`ms` `-0.50%`|1.246`ms` `-1.32%`|
| 1964 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int64'>, -8)|34.580`μs`|36.054`μs` `4.26%`|34.124`μs` `-1.32%`|
| 1965 |bench_ufunc.UFunc.time_ufunc_types('left_shift')|114.954`μs`|113.873`μs` `-0.94%`|113.441`μs` `-1.32%`|
| 1966 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 2, 'd')|78.138`μs`|78.894`μs` `0.97%`|77.110`μs` `-1.32%`|
| 1967 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 4, 1, 'f')|1.087`ms`|1.080`ms` `-0.65%`|1.072`ms` `-1.31%`|
| 1968 |bench_linalg.Eindot.time_einsum_ij_jk_a_b|10.001`ms`|9.948`ms` `-0.53%`|9.870`ms` `-1.31%`|
| 1969 |bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'object'>)|3.719`μs`|3.733`μs` `0.38%`|3.670`μs` `-1.31%`|
| 1970 |bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'str'>)|11.331`μs`|11.873`μs` `4.78%`|11.183`μs` `-1.31%`|
| 1971 |bench_lib.Nan.time_nanmean(200000, 0)|1.435`ms`|1.449`ms` `0.99%`|1.417`ms` `-1.30%`|
| 1972 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 2, 'd')|1.208`ms`|1.212`ms` `0.35%`|1.192`ms` `-1.30%`|
| 1973 |bench_function_base.Sort.time_argsort('heap', 'float64', ('sorted_block', 1000))|728.161`μs`|730.774`μs` `0.36%`|718.757`μs` `-1.29%`|
| 1974 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'longfloat')|21.376`μs`|22.737`μs` `6.37%`|21.100`μs` `-1.29%`|
| 1975 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 4, 'D')|43.218`μs`|44.178`μs` `2.22%`|42.660`μs` `-1.29%`|
| 1976 |bench_shape_base.Block2D.time_block2d((128, 128), 'uint64', (4, 4))|283.839`μs`|289.895`μs` `2.13%`|280.178`μs` `-1.29%`|
| 1977 |bench_function_base.Median.time_even_inplace|89.787`μs`|90.688`μs` `1.00%`|88.631`μs` `-1.29%`|
| 1978 |bench_io.LoadtxtReadUint64Integers.time_read_uint64_neg_values(550)|198.811`μs`|200.153`μs` `0.67%`|196.252`μs` `-1.29%`|
| 1979 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 2, 'd')|780.045`μs`|774.757`μs` `-0.68%`|770.041`μs` `-1.28%`|
| 1980 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 2, 'd')|2.355`ms`|2.345`ms` `-0.42%`|2.325`ms` `-1.27%`|
| 1981 |bench_itemselection.PutMask.time_dense(False, 'float16')|4.009`μs`|4.157`μs` `3.70%`|3.958`μs` `-1.27%`|
| 1982 |bench_shape_base.Block2D.time_block2d((64, 64), 'uint8', (4, 4))|135.819`μs`|135.201`μs` `-0.45%`|134.099`μs` `-1.27%`|
| 1983 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 4, 'f')|59.125`μs`|59.636`μs` `0.87%`|58.378`μs` `-1.26%`|
| 1984 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 1, 'f')|1.766`ms`|1.755`ms` `-0.64%`|1.744`ms` `-1.26%`|
| 1985 |bench_scalar.ScalarMath.time_multiplication('complex128')|924.439`ns`|916.620`ns` `-0.85%`|912.962`ns` `-1.24%`|
| 1986 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 1, 'd')|1.073`ms`|1.134`ms` `5.69%`|1.060`ms` `-1.24%`|
| 1987 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 2, 1, 'd')|778.458`μs`|769.686`μs` `-1.13%`|768.829`μs` `-1.24%`|
| 1988 |bench_function_base.Median.time_even|114.008`μs`|113.520`μs` `-0.43%`|112.600`μs` `-1.24%`|
| 1989 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 2, 1, 'f')|46.932`μs`|47.350`μs` `0.89%`|46.352`μs` `-1.24%`|
| 1990 |bench_core.PackBits.time_packbits_axis0(<class 'numpy.uint64'>)|1.344`ms`|1.332`ms` `-0.91%`|1.327`ms` `-1.23%`|
| 1991 |bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint16', (4, 4))|1.231`ms`|1.226`ms` `-0.44%`|1.216`ms` `-1.23%`|
| 1992 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 2, 1, 'd')|52.353`μs`|51.998`μs` `-0.68%`|51.710`μs` `-1.23%`|
| 1993 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 2, 2, 'f')|92.322`μs`|95.975`μs` `3.96%`|91.191`μs` `-1.22%`|
| 1994 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 2, 1, 'd')|57.160`μs`|56.856`μs` `-0.53%`|56.461`μs` `-1.22%`|
| 1995 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 4, 'd')|1.140`ms`|1.218`ms` `6.82%`|1.126`ms` `-1.22%`|
| 1996 |bench_core.VarComplex.time_var(10000)|188.540`μs`|190.183`μs` `0.87%`|186.238`μs` `-1.22%`|
| 1997 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 2, 'd')|152.881`μs`|164.182`μs` `7.39%`|151.014`μs` `-1.22%`|
| 1998 |bench_array_coercion.ArrayCoercionSmall.time_array_invalid_kwarg(1)|2.253`μs`|2.243`μs` `-0.45%`|2.226`μs` `-1.22%`|
| 1999 |bench_core.UnpackBits.time_unpackbits_axis1|115.780`μs`|115.150`μs` `-0.54%`|114.372`μs` `-1.22%`|
| 2000 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 1, 2, 'f')|2.286`ms`|2.410`ms` `5.43%`|2.258`ms` `-1.21%`|
| 2001 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 1, 'd')|468.831`μs`|468.330`μs` `-0.11%`|463.150`μs` `-1.21%`|
| 2002 |bench_function_base.Sort.time_argsort('heap', 'int64', ('uniform',))|34.956`μs`|34.892`μs` `-0.18%`|34.534`μs` `-1.21%`|
| 2003 |bench_io.LoadtxtReadUint64Integers.time_read_uint64(10000)|3.264`ms`|3.245`ms` `-0.60%`|3.225`ms` `-1.21%`|
| 2004 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'radians'>, 2, 2, 'f')|142.540`μs`|143.748`μs` `0.85%`|140.821`μs` `-1.21%`|
| 2005 |bench_core.Core.time_hstack_l|23.364`μs`|23.599`μs` `1.01%`|23.083`μs` `-1.20%`|
| 2006 |bench_linalg.Einsum.time_einsum_multiply(<class 'numpy.float64'>)|156.400`μs`|165.600`μs` `5.88%`|154.518`μs` `-1.20%`|
| 2007 |bench_function_base.Sort.time_sort('quick', 'int16', ('uniform',))|61.581`μs`|65.710`μs` `6.71%`|60.842`μs` `-1.20%`|
| 2008 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 2, 'f')|1.223`ms`|1.217`ms` `-0.49%`|1.208`ms` `-1.20%`|
| 2009 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 1, 4, 'd')|983.852`μs`|985.884`μs` `0.21%`|972.217`μs` `-1.18%`|
| 2010 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 1, 1, 'd')|142.603`μs`|142.790`μs` `0.13%`|140.917`μs` `-1.18%`|
| 2011 |bench_ma.UFunc.time_2d(False, True, 1000)|610.335`μs`|607.770`μs` `-0.42%`|603.131`μs` `-1.18%`|
| 2012 |bench_function_base.Sort.time_sort('heap', 'float64', ('ordered',))|458.617`μs`|473.831`μs` `3.32%`|453.213`μs` `-1.18%`|
| 2013 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 2, 'd')|917.843`μs`|930.925`μs` `1.43%`|907.050`μs` `-1.18%`|
| 2014 |bench_function_base.Sort.time_argsort('merge', 'int64', ('reversed',))|17.939`μs`|17.829`μs` `-0.61%`|17.729`μs` `-1.17%`|
| 2015 |bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'object'>)|613.343`μs`|607.329`μs` `-0.98%`|606.153`μs` `-1.17%`|
| 2016 |bench_shape_base.Block2D.time_block2d((128, 128), 'uint8', (2, 2))|81.938`μs`|81.891`μs` `-0.06%`|80.982`μs` `-1.17%`|
| 2017 |bench_linalg.Linalg.time_op('pinv', 'complex128')|9.226`ms`|13.339`ms` `44.58%`|9.118`ms` `-1.17%`|
| 2018 |bench_ufunc.UFunc.time_ufunc_types('absolute')|1.042`ms`|1.043`ms` `0.04%`|1.030`ms` `-1.16%`|
| 2019 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'complex64')|9.600`μs`|9.711`μs` `1.16%`|9.489`μs` `-1.16%`|
| 2020 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'numpy.int32'>)|20.389`μs`|20.646`μs` `1.26%`|20.154`μs` `-1.15%`|
| 2021 |bench_core.CountNonzero.time_count_nonzero(1, 100, <class 'numpy.int16'>)|1.669`μs`|1.691`μs` `1.27%`|1.650`μs` `-1.15%`|
| 2022 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 2, 1, 'd')|1.856`ms`|1.860`ms` `0.20%`|1.835`ms` `-1.15%`|
| 2023 |bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'numpy.int8'>)|18.327`μs`|18.526`μs` `1.09%`|18.116`μs` `-1.15%`|
| 2024 |bench_scalar.ScalarMath.time_addition('longfloat')|1.016`μs`|1.013`μs` `-0.29%`|1.005`μs` `-1.14%`|
| 2025 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 4, 'd')|1.528`ms`|1.520`ms` `-0.52%`|1.511`ms` `-1.14%`|
| 2026 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 1, 1, 'd')|1.044`ms`|1.090`ms` `4.42%`|1.032`ms` `-1.14%`|
| 2027 |bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype([1])|4.373`μs`|4.376`μs` `0.06%`|4.323`μs` `-1.14%`|
| 2028 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 4, 2, 'd')|2.344`ms`|2.324`ms` `-0.86%`|2.318`ms` `-1.13%`|
| 2029 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsinh'>, 4, 2, 'f')|2.280`ms`|2.274`ms` `-0.27%`|2.254`ms` `-1.13%`|
| 2030 |bench_scalar.ScalarMath.time_multiplication('complex256')|1.028`μs`|1.018`μs` `-0.98%`|1.017`μs` `-1.12%`|
| 2031 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 1, 'd')|1.046`ms`|1.097`ms` `4.87%`|1.034`ms` `-1.12%`|
| 2032 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 2, 'd')|63.363`μs`|65.259`μs` `2.99%`|62.654`μs` `-1.12%`|
| 2033 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cbrt'>, 4, 4, 'd')|2.158`ms`|2.158`ms` `0.00%`|2.134`ms` `-1.11%`|
| 2034 |bench_itemselection.PutMask.time_dense(True, 'complex256')|5.597`μs`|5.645`μs` `0.86%`|5.535`μs` `-1.11%`|
| 2035 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 4, 1, 'd')|166.219`μs`|172.332`μs` `3.68%`|164.405`μs` `-1.09%`|
| 2036 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint32'>, 8)|14.800`μs`|14.688`μs` `-0.76%`|14.639`μs` `-1.09%`|
| 2037 |bench_lib.Nan.time_nancumsum(200000, 50.0)|2.682`ms`|2.682`ms` `-0.01%`|2.653`ms` `-1.09%`|
| 2038 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'numpy.int64'>)|72.947`μs`|73.299`μs` `0.48%`|72.156`μs` `-1.09%`|
| 2039 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 1, 2, 'd')|66.649`μs`|67.620`μs` `1.46%`|65.926`μs` `-1.08%`|
| 2040 |bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'object'>)|3.881`ms`|3.943`ms` `1.60%`|3.839`ms` `-1.08%`|
| 2041 |bench_io.LoadtxtCSVSkipRows.time_skiprows_csv(0)|105.136`ms`|104.704`ms` `-0.41%`|104.001`ms` `-1.08%`|
| 2042 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 2, 'f')|38.759`μs`|38.488`μs` `-0.70%`|38.341`μs` `-1.08%`|
| 2043 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'numpy.int64'>)|19.842`μs`|19.669`μs` `-0.87%`|19.628`μs` `-1.08%`|
| 2044 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 4, 'f')|65.484`μs`|65.159`μs` `-0.50%`|64.780`μs` `-1.08%`|
| 2045 |bench_io.Copy.time_strided_copy('complex64')|18.189`μs`|18.071`μs` `-0.65%`|17.994`μs` `-1.07%`|
| 2046 |bench_function_base.Sort.time_argsort('quick', 'int64', ('ordered',))|67.461`μs`|66.841`μs` `-0.92%`|66.737`μs` `-1.07%`|
| 2047 |bench_core.CountNonzero.time_count_nonzero_axis(3, 10000, <class 'numpy.int8'>)|73.210`μs`|80.348`μs` `9.75%`|72.432`μs` `-1.06%`|
| 2048 |bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'bool'>)|15.040`μs`|15.179`μs` `0.93%`|14.881`μs` `-1.06%`|
| 2049 |bench_scalar.ScalarMath.time_abs('complex256')|1.080`μs`|1.096`μs` `1.46%`|1.069`μs` `-1.05%`|
| 2050 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 1, 'd')|85.318`μs`|85.416`μs` `0.11%`|84.420`μs` `-1.05%`|
| 2051 |bench_function_base.Sort.time_sort('quick', 'int64', ('uniform',))|65.189`μs`|65.352`μs` `0.25%`|64.504`μs` `-1.05%`|
| 2052 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 2, 'f')|41.835`μs`|42.180`μs` `0.82%`|41.395`μs` `-1.05%`|
| 2053 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int32'>, 43)|14.530`μs`|18.217`μs` `25.37%`|14.378`μs` `-1.04%`|
| 2054 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 1, 4, 'f')|507.259`μs`|514.323`μs` `1.39%`|501.982`μs` `-1.04%`|
| 2055 |bench_io.Copy.time_cont_assign('float32')|3.777`μs`|3.766`μs` `-0.28%`|3.738`μs` `-1.03%`|
| 2056 |bench_ma.UFunc.time_2d(True, False, 10)|62.380`μs`|62.269`μs` `-0.18%`|61.743`μs` `-1.02%`|
| 2057 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 2, 'd')|2.454`ms`|3.429`ms` `39.74%`|2.429`ms` `-1.02%`|
| 2058 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 2, 2, 'f')|52.115`μs`|52.328`μs` `0.41%`|51.585`μs` `-1.02%`|
| 2059 |bench_core.VarComplex.time_var(100)|77.506`μs`|76.968`μs` `-0.69%`|76.718`μs` `-1.02%`|
| 2060 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 4, 'F')|15.556`μs`|25.167`μs` `61.78%`|15.399`μs` `-1.01%`|
| 2061 |bench_lib.Nan.time_nanvar(200, 2.0)|159.821`μs`|163.352`μs` `2.21%`|158.209`μs` `-1.01%`|
| 2062 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 1, 'd')|1.456`ms`|1.458`ms` `0.08%`|1.442`ms` `-1.00%`|
| 2063 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'reciprocal'>, 2, 4, 'f')|65.885`μs`|65.833`μs` `-0.08%`|65.225`μs` `-1.00%`|
| 2064 |bench_itemselection.Take.time_contiguous((2, 1000, 1), 'clip', 'int32')|10.283`μs`|10.396`μs` `1.10%`|10.181`μs` `-0.99%`|
| 2065 |bench_lib.Unique.time_unique(200000, 0)|14.351`ms`|14.247`ms` `-0.73%`|14.208`ms` `-0.99%`|
| 2066 |bench_function_base.Sort.time_sort('quick', 'int64', ('sorted_block', 100))|340.486`μs`|339.664`μs` `-0.24%`|337.103`μs` `-0.99%`|
| 2067 |bench_core.CorrConv.time_convolve(1000, 10, 'valid')|12.556`μs`|12.663`μs` `0.85%`|12.431`μs` `-0.99%`|
| 2068 |bench_core.Core.time_zeros_100|1.145`μs`|1.192`μs` `4.05%`|1.134`μs` `-0.99%`|
| 2069 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 2, 1, 'd')|898.469`μs`|926.050`μs` `3.07%`|889.633`μs` `-0.98%`|
| 2070 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int64'>, 8)|34.311`μs`|44.348`μs` `29.25%`|33.974`μs` `-0.98%`|
| 2071 |bench_shape_base.Block2D.time_block2d((64, 64), 'uint32', (2, 2))|81.121`μs`|80.671`μs` `-0.55%`|80.328`μs` `-0.98%`|
| 2072 |bench_array_coercion.ArrayCoercionSmall.time_ascontiguousarray([1])|2.753`μs`|2.763`μs` `0.36%`|2.727`μs` `-0.98%`|
| 2073 |bench_core.CorrConv.time_correlate(50, 1000, 'valid')|45.738`μs`|45.296`μs` `-0.97%`|45.292`μs` `-0.97%`|
| 2074 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 4, 'f')|2.081`ms`|2.064`ms` `-0.79%`|2.061`ms` `-0.97%`|
| 2075 |bench_itemselection.Take.time_contiguous((1000, 3), 'raise', 'complex256')|51.059`μs`|50.866`μs` `-0.38%`|50.566`μs` `-0.97%`|
| 2076 |bench_lib.Nan.time_nanargmax(200000, 0.1)|1.156`ms`|1.146`ms` `-0.94%`|1.145`ms` `-0.96%`|
| 2077 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 4, 'd')|937.555`μs`|931.086`μs` `-0.69%`|928.547`μs` `-0.96%`|
| 2078 |bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'numpy.int64'>)|18.379`μs`|18.742`μs` `1.98%`|18.206`μs` `-0.94%`|
| 2079 |bench_lib.Nan.time_nansum(200000, 2.0)|1.165`ms`|1.194`ms` `2.47%`|1.154`ms` `-0.94%`|
| 2080 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 2, 2, 'f')|51.719`μs`|51.531`μs` `-0.36%`|51.235`μs` `-0.94%`|
| 2081 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 1, 'D')|48.273`μs`|47.965`μs` `-0.64%`|47.822`μs` `-0.93%`|
| 2082 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 2, 2, 'd')|1.076`ms`|1.129`ms` `4.89%`|1.066`ms` `-0.92%`|
| 2083 |bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'numpy.int64'>)|1.793`μs`|1.811`μs` `1.02%`|1.776`μs` `-0.92%`|
| 2084 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 10000, <class 'numpy.int8'>)|49.053`μs`|49.607`μs` `1.13%`|48.605`μs` `-0.91%`|
| 2085 |bench_function_base.Sort.time_sort('merge', 'int64', ('sorted_block', 100))|65.146`μs`|65.383`μs` `0.36%`|64.552`μs` `-0.91%`|
| 2086 |bench_function_base.Sort.time_argsort('quick', 'int64', ('random',))|522.604`μs`|521.355`μs` `-0.24%`|517.855`μs` `-0.91%`|
| 2087 |bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'object'>)|126.590`ms`|129.042`ms` `1.94%`|125.440`ms` `-0.91%`|
| 2088 |bench_array_coercion.ArrayCoercionSmall.time_array_all_kwargs(array([5]))|2.257`μs`|2.255`μs` `-0.07%`|2.236`μs` `-0.91%`|
| 2089 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'object'>)|32.272`μs`|32.806`μs` `1.66%`|31.979`μs` `-0.91%`|
| 2090 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 4, 'F')|12.771`μs`|13.523`μs` `5.89%`|12.657`μs` `-0.90%`|
| 2091 |bench_itemselection.PutMask.time_sparse(True, 'int32')|3.597`μs`|3.711`μs` `3.17%`|3.565`μs` `-0.89%`|
| 2092 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 1, 'd')|1.147`ms`|1.175`ms` `2.46%`|1.137`ms` `-0.88%`|
| 2093 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('float64', 100000)|28.269`ms`|28.586`ms` `1.12%`|28.021`ms` `-0.88%`|
| 2094 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('conjugate', 4, 'D')|19.030`μs`|18.951`μs` `-0.42%`|18.864`μs` `-0.87%`|
| 2095 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 1, 4, 'd')|107.287`μs`|106.389`μs` `-0.84%`|106.356`μs` `-0.87%`|
| 2096 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 4, 'D')|28.669`μs`|29.027`μs` `1.25%`|28.421`μs` `-0.86%`|
| 2097 |bench_core.CorrConv.time_correlate(1000, 10, 'valid')|6.864`μs`|6.830`μs` `-0.50%`|6.805`μs` `-0.86%`|
| 2098 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 10000, <class 'object'>)|3.850`ms`|3.915`ms` `1.69%`|3.817`ms` `-0.86%`|
| 2099 |bench_core.VarComplex.time_var(10)|71.316`μs`|72.029`μs` `1.00%`|70.706`μs` `-0.86%`|
| 2100 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 1, 'f')|21.631`μs`|22.517`μs` `4.10%`|21.446`μs` `-0.85%`|
| 2101 |bench_function_base.Select.time_select|119.778`μs`|119.782`μs` `0.00%`|118.763`μs` `-0.85%`|
| 2102 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'floor'>, 1, 1, 'd')|39.416`μs`|39.638`μs` `0.56%`|39.083`μs` `-0.85%`|
| 2103 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 4, 2, 'f')|2.199`ms`|2.196`ms` `-0.14%`|2.180`ms` `-0.85%`|
| 2104 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'positive'>, 1, 1, 'f')|45.659`μs`|45.760`μs` `0.22%`|45.273`μs` `-0.84%`|
| 2105 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('object', 100000)|53.924`ms`|53.779`ms` `-0.27%`|53.471`ms` `-0.84%`|
| 2106 |bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'numpy.int8'>)|1.683`μs`|1.703`μs` `1.18%`|1.669`μs` `-0.84%`|
| 2107 |bench_shape_base.Block2D.time_block2d((1024, 1024), 'uint16', (2, 2))|1.053`ms`|1.070`ms` `1.66%`|1.044`ms` `-0.84%`|
| 2108 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 4, 'd')|109.212`μs`|109.366`μs` `0.14%`|108.302`μs` `-0.83%`|
| 2109 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 1, 'f')|888.308`μs`|890.717`μs` `0.27%`|880.925`μs` `-0.83%`|
| 2110 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('divide', 4, 'F')|35.101`μs`|36.565`μs` `4.17%`|34.810`μs` `-0.83%`|
| 2111 |bench_ma.UFunc.time_scalar_1d(True, False, 1000)|92.425`μs`|93.046`μs` `0.67%`|91.661`μs` `-0.83%`|
| 2112 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 4, 'f')|1.111`ms`|1.126`ms` `1.33%`|1.102`ms` `-0.83%`|
| 2113 |bench_itemselection.PutMask.time_sparse(False, 'complex64')|3.993`μs`|4.112`μs` `2.98%`|3.960`μs` `-0.82%`|
| 2114 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 4, 'd')|2.425`ms`|2.453`ms` `1.15%`|2.406`ms` `-0.82%`|
| 2115 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 4, 'd')|124.887`μs`|125.643`μs` `0.60%`|123.868`μs` `-0.82%`|
| 2116 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 2, 'd')|49.286`μs`|49.496`μs` `0.43%`|48.884`μs` `-0.81%`|
| 2117 |bench_shape_base.Block2D.time_block2d((32, 32), 'uint64', (2, 2))|69.644`μs`|71.084`μs` `2.07%`|69.089`μs` `-0.80%`|
| 2118 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'complex64')|13.301`μs`|13.344`μs` `0.32%`|13.195`μs` `-0.79%`|
| 2119 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tanh'>, 4, 4, 'd')|2.081`ms`|2.069`ms` `-0.57%`|2.064`ms` `-0.79%`|
| 2120 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 4, 2, 'f')|447.663`μs`|445.046`μs` `-0.58%`|444.129`μs` `-0.79%`|
| 2121 |bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'object'>)|1.317`ms`|1.405`ms` `6.67%`|1.307`ms` `-0.79%`|
| 2122 |bench_scalar.ScalarMath.time_abs('complex64')|1.061`μs`|1.063`μs` `0.20%`|1.053`μs` `-0.78%`|
| 2123 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 2, 4, 'd')|1.339`ms`|1.346`ms` `0.52%`|1.329`ms` `-0.77%`|
| 2124 |bench_shape_base.Block2D.time_block2d((16, 16), 'uint8', (4, 4))|120.024`μs`|120.573`μs` `0.46%`|119.104`μs` `-0.77%`|
| 2125 |bench_indexing.Indexing.time_op('indexes_', 'np.ix_(I, I)', '')|1.631`ms`|1.629`ms` `-0.10%`|1.619`ms` `-0.76%`|
| 2126 |bench_itemselection.Take.time_contiguous((1000, 3), 'clip', 'longfloat')|29.229`μs`|29.384`μs` `0.53%`|29.006`μs` `-0.76%`|
| 2127 |bench_function_base.Sort.time_argsort('merge', 'int16', ('sorted_block', 1000))|89.653`μs`|89.216`μs` `-0.49%`|88.976`μs` `-0.75%`|
| 2128 |bench_function_base.Sort.time_argsort('merge', 'int16', ('random',))|98.182`μs`|102.440`μs` `4.34%`|97.442`μs` `-0.75%`|
| 2129 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 1, 'f')|94.067`μs`|95.323`μs` `1.34%`|93.366`μs` `-0.75%`|
| 2130 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 1, 4, 'f')|935.601`μs`|946.842`μs` `1.20%`|928.634`μs` `-0.74%`|
| 2131 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 4, 2, 'f')|59.571`μs`|59.612`μs` `0.07%`|59.130`μs` `-0.74%`|
| 2132 |bench_ufunc.UFunc.time_ufunc_types('isfinite')|189.056`μs`|188.058`μs` `-0.53%`|187.666`μs` `-0.74%`|
| 2133 |bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'numpy.int64'>)|71.315`μs`|71.742`μs` `0.60%`|70.792`μs` `-0.73%`|
| 2134 |bench_core.CorrConv.time_correlate(100000, 10000, 'valid')|949.606`ms`|953.428`ms` `0.40%`|942.688`ms` `-0.73%`|
| 2135 |bench_random.Random.time_rng('poisson 10')|925.976`μs`|923.217`μs` `-0.30%`|919.259`μs` `-0.73%`|
| 2136 |bench_lib.Nan.time_nanmedian(200, 0.1)|85.338`μs`|84.759`μs` `-0.68%`|84.720`μs` `-0.72%`|
| 2137 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 4, 2, 'd')|960.620`μs`|953.717`μs` `-0.72%`|953.676`μs` `-0.72%`|
| 2138 |bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'numpy.int16'>)|19.957`μs`|20.885`μs` `4.65%`|19.815`μs` `-0.71%`|
| 2139 |bench_linalg.Eindot.time_tensordot_a_b_axes_1_0_0_1|35.661`ms`|36.121`ms` `1.29%`|35.406`ms` `-0.71%`|
| 2140 |bench_core.CorrConv.time_convolve(100000, 10000, 'valid')|945.565`ms`|962.550`ms` `1.80%`|938.843`ms` `-0.71%`|
| 2141 |bench_core.CountNonzero.time_count_nonzero_axis(2, 10000, <class 'object'>)|2.579`ms`|2.642`ms` `2.43%`|2.561`ms` `-0.71%`|
| 2142 |bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'bool'>)|1.674`μs`|1.705`μs` `1.84%`|1.662`μs` `-0.71%`|
| 2143 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 1, 'f')|139.839`μs`|140.928`μs` `0.78%`|138.858`μs` `-0.70%`|
| 2144 |bench_function_base.Sort.time_argsort('quick', 'int64', ('sorted_block', 1000))|315.409`μs`|314.548`μs` `-0.27%`|313.245`μs` `-0.69%`|
| 2145 |bench_ma.UFunc.time_1d(True, False, 1000)|81.854`μs`|81.887`μs` `0.04%`|81.296`μs` `-0.68%`|
| 2146 |bench_itemselection.Take.time_contiguous((1000, 1), 'wrap', 'complex128')|13.276`μs`|13.655`μs` `2.85%`|13.186`μs` `-0.68%`|
| 2147 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 1, 'f')|337.539`μs`|340.321`μs` `0.82%`|335.261`μs` `-0.67%`|
| 2148 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 1, 'd')|1.401`ms`|1.414`ms` `0.91%`|1.391`ms` `-0.67%`|
| 2149 |bench_core.CorrConv.time_convolve(1000, 100, 'valid')|91.609`μs`|92.488`μs` `0.96%`|90.992`μs` `-0.67%`|
| 2150 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 1, 1, 'f')|45.351`μs`|45.451`μs` `0.22%`|45.046`μs` `-0.67%`|
| 2151 |bench_shape_base.Block.time_nested(100)|1.005`ms`|1.006`ms` `0.09%`|998.109`μs` `-0.67%`|
| 2152 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('str', 100000)|350.308`ms`|348.610`ms` `-0.48%`|347.971`ms` `-0.67%`|
| 2153 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 1, 'f')|46.502`μs`|50.603`μs` `8.82%`|46.203`μs` `-0.64%`|
| 2154 |bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'numpy.int32'>)|6.637`μs`|6.601`μs` `-0.54%`|6.594`μs` `-0.64%`|
| 2155 |bench_app.LaplaceInplace.time_it('normal')|610.528`ms`|638.197`ms` `4.53%`|606.625`ms` `-0.64%`|
| 2156 |bench_itemselection.PutMask.time_sparse(True, 'int16')|3.732`μs`|3.736`μs` `0.11%`|3.708`μs` `-0.63%`|
| 2157 |bench_core.Core.time_eye_3000|5.671`ms`|5.650`ms` `-0.36%`|5.635`ms` `-0.63%`|
| 2158 |bench_scalar.ScalarMath.time_abs('float16')|1.079`μs`|1.096`μs` `1.60%`|1.072`μs` `-0.63%`|
| 2159 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 1000000, <class 'object'>)|377.973`ms`|385.481`ms` `1.99%`|375.601`ms` `-0.63%`|
| 2160 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'tan'>, 2, 4, 'f')|1.433`ms`|2.546`ms` `77.61%`|1.424`ms` `-0.62%`|
| 2161 |bench_shape_base.Block.time_nested(1)|105.822`μs`|105.367`μs` `-0.43%`|105.168`μs` `-0.62%`|
| 2162 |bench_function_base.Sort.time_sort('heap', 'int16', ('ordered',))|378.607`μs`|382.874`μs` `1.13%`|376.271`μs` `-0.62%`|
| 2163 |bench_ufunc.UFunc.time_ufunc_types('less')|576.733`μs`|578.474`μs` `0.30%`|573.190`μs` `-0.61%`|
| 2164 |bench_itemselection.Take.time_contiguous((1000, 2), 'wrap', 'int16')|7.425`μs`|7.445`μs` `0.27%`|7.379`μs` `-0.61%`|
| 2165 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'numpy.int32'>)|19.394`μs`|19.323`μs` `-0.37%`|19.276`μs` `-0.61%`|
| 2166 |bench_random.Random.time_rng('normal')|40.228`μs`|40.802`μs` `1.43%`|39.984`μs` `-0.61%`|
| 2167 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 10000, <class 'object'>)|2.615`ms`|2.660`ms` `1.72%`|2.599`ms` `-0.61%`|
| 2168 |bench_shape_base.Block.time_block_simple_row_wise(1)|20.066`μs`|20.063`μs` `-0.02%`|19.946`μs` `-0.60%`|
| 2169 |bench_core.CountNonzero.time_count_nonzero_axis(2, 100, <class 'numpy.int8'>)|19.297`μs`|19.670`μs` `1.94%`|19.182`μs` `-0.60%`|
| 2170 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'expm1'>, 2, 2, 'f')|1.038`ms`|1.035`ms` `-0.32%`|1.032`ms` `-0.59%`|
| 2171 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 1, 2, 'f')|42.196`μs`|42.212`μs` `0.04%`|41.950`μs` `-0.58%`|
| 2172 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('object', 10)|17.993`μs`|17.924`μs` `-0.38%`|17.888`μs` `-0.58%`|
| 2173 |bench_core.CorrConv.time_correlate(100000, 10000, 'full')|1.057`s`|1.054`s` `-0.22%`|1.051`s` `-0.58%`|
| 2174 |bench_ufunc.UFunc.time_ufunc_types('invert')|27.406`μs`|27.637`μs` `0.84%`|27.248`μs` `-0.58%`|
| 2175 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('int64', 10000)|1.496`ms`|1.509`ms` `0.90%`|1.487`ms` `-0.57%`|
| 2176 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 4, 2, 'f')|144.156`μs`|143.852`μs` `-0.21%`|143.330`μs` `-0.57%`|
| 2177 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 2, 2, 'f')|51.232`μs`|51.842`μs` `1.19%`|50.940`μs` `-0.57%`|
| 2178 |bench_core.CountNonzero.time_count_nonzero_axis(3, 100, <class 'object'>)|59.055`μs`|58.737`μs` `-0.54%`|58.718`μs` `-0.57%`|
| 2179 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 4, 'D')|48.680`μs`|56.446`μs` `15.95%`|48.404`μs` `-0.57%`|
| 2180 |bench_ufunc_strides.Unary.time_ufunc(<ufunc '_ones_like'>, 1, 1, 'd')|38.711`μs`|38.658`μs` `-0.14%`|38.497`μs` `-0.55%`|
| 2181 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 1, 2, 'd')|1.231`ms`|1.237`ms` `0.45%`|1.225`ms` `-0.55%`|
| 2182 |bench_io.Copy.time_strided_copy('int8')|10.906`μs`|11.120`μs` `1.97%`|10.847`μs` `-0.54%`|
| 2183 |bench_core.CorrConv.time_convolve(100000, 100, 'full')|9.018`ms`|9.036`ms` `0.20%`|8.969`ms` `-0.54%`|
| 2184 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 4, 'f')|981.394`μs`|998.055`μs` `1.70%`|976.176`μs` `-0.53%`|
| 2185 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'longfloat')|21.419`μs`|22.050`μs` `2.95%`|21.305`μs` `-0.53%`|
| 2186 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 1, 'f')|1.984`ms`|2.052`ms` `3.39%`|1.974`ms` `-0.53%`|
| 2187 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 4, 1, 'd')|79.877`μs`|81.083`μs` `1.51%`|79.461`μs` `-0.52%`|
| 2188 |bench_itemselection.PutMask.time_dense(True, 'complex128')|4.043`μs`|4.133`μs` `2.22%`|4.022`μs` `-0.52%`|
| 2189 |bench_core.CorrConv.time_convolve(100000, 1000, 'full')|103.248`ms`|104.018`ms` `0.75%`|102.722`ms` `-0.51%`|
| 2190 |bench_function_base.Sort.time_sort('quick', 'int16', ('random',))|392.189`μs`|407.575`μs` `3.92%`|390.207`μs` `-0.51%`|
| 2191 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sign'>, 1, 2, 'd')|126.854`μs`|129.227`μs` `1.87%`|126.214`μs` `-0.50%`|
| 2192 |bench_core.CountNonzero.time_count_nonzero_axis(3, 1000000, <class 'object'>)|379.700`ms`|390.514`ms` `2.85%`|377.787`ms` `-0.50%`|
| 2193 |bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'bool'>)|785.519`μs`|839.686`μs` `6.90%`|781.579`μs` `-0.50%`|
| 2194 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 1, 'd')|2.231`ms`|2.232`ms` `0.08%`|2.220`ms` `-0.50%`|
| 2195 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int64'>, -43)|34.553`μs`|45.986`μs` `33.09%`|34.382`μs` `-0.49%`|
| 2196 |bench_random.Bounded.time_bounded('MT19937', [<class 'numpy.uint8'>, 64])|647.825`μs`|645.756`μs` `-0.32%`|644.631`μs` `-0.49%`|
| 2197 |bench_lib.Nan.time_nanmax(200000, 90.0)|102.205`μs`|199.682`μs` `95.37%`|101.703`μs` `-0.49%`|
| 2198 |bench_lib.Nan.time_nanargmin(200, 50.0)|54.388`μs`|55.222`μs` `1.53%`|54.122`μs` `-0.49%`|
| 2199 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 1, 2, 'f')|938.351`μs`|944.592`μs` `0.67%`|933.759`μs` `-0.49%`|
| 2200 |bench_core.CorrConv.time_convolve(100000, 100, 'valid')|8.949`ms`|8.970`ms` `0.24%`|8.905`ms` `-0.49%`|
| 2201 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 4, 4, 'f')|373.031`μs`|372.331`μs` `-0.19%`|371.228`μs` `-0.48%`|
| 2202 |bench_array_coercion.ArrayCoercionSmall.time_asarray_dtype(array([5]))|2.657`μs`|2.693`μs` `1.35%`|2.644`μs` `-0.48%`|
| 2203 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'absolute'>, 4, 2, 'f')|59.800`μs`|60.096`μs` `0.50%`|59.517`μs` `-0.47%`|
| 2204 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (1), 4, 4, 'f')|74.266`μs`|75.372`μs` `1.49%`|73.919`μs` `-0.47%`|
| 2205 |bench_core.CorrConv.time_correlate(100000, 1000, 'full')|103.582`ms`|103.709`ms` `0.12%`|103.106`ms` `-0.46%`|
| 2206 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sqrt'>, 2, 1, 'd')|86.575`μs`|127.912`μs` `47.75%`|86.178`μs` `-0.46%`|
| 2207 |bench_ufunc.UFunc.time_ufunc_types('log1p')|3.514`ms`|3.541`ms` `0.76%`|3.498`ms` `-0.46%`|
| 2208 |bench_io.LoadtxtUseColsCSV.time_loadtxt_usecols_csv([1, 3, 5, 7])|2.167`ms`|2.196`ms` `1.34%`|2.157`ms` `-0.45%`|
| 2209 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 1, 2, 'f')|344.785`μs`|343.291`μs` `-0.43%`|343.224`μs` `-0.45%`|
| 2210 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'numpy.int8'>)|20.539`μs`|20.595`μs` `0.27%`|20.447`μs` `-0.45%`|
| 2211 |bench_ufunc.UFunc.time_ufunc_types('logical_not')|217.612`μs`|218.176`μs` `0.26%`|216.640`μs` `-0.45%`|
| 2212 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp'>, 1, 2, 'd')|684.308`μs`|684.381`μs` `0.01%`|681.288`μs` `-0.44%`|
| 2213 |bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'bool'>)|1.663`μs`|1.676`μs` `0.80%`|1.656`μs` `-0.44%`|
| 2214 |bench_linalg.Eindot.time_dot_trans_atc_a|25.243`ms`|25.193`ms` `-0.20%`|25.132`ms` `-0.44%`|
| 2215 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arcsin'>, 2, 2, 'f')|898.351`μs`|900.800`μs` `0.27%`|894.425`μs` `-0.44%`|
| 2216 |bench_core.CountNonzero.time_count_nonzero(1, 1000000, <class 'numpy.int8'>)|71.298`μs`|71.054`μs` `-0.34%`|70.988`μs` `-0.44%`|
| 2217 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 2, 2, 'd')|77.974`μs`|77.901`μs` `-0.09%`|77.640`μs` `-0.43%`|
| 2218 |bench_function_base.Percentile.time_quartile|306.337`μs`|307.836`μs` `0.49%`|305.032`μs` `-0.43%`|
| 2219 |bench_random.RNG.time_raw('PCG64')|834.631`μs`|856.591`μs` `2.63%`|831.123`μs` `-0.42%`|
| 2220 |bench_function_base.Sort.time_argsort('quick', 'int16', ('sorted_block', 1000))|299.483`μs`|298.473`μs` `-0.34%`|298.225`μs` `-0.42%`|
| 2221 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 1, 2, 'f')|141.755`μs`|142.610`μs` `0.60%`|141.160`μs` `-0.42%`|
| 2222 |bench_lib.Nan.time_nanmedian(200, 90.0)|100.846`μs`|102.769`μs` `1.91%`|100.423`μs` `-0.42%`|
| 2223 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log'>, 1, 4, 'd')|845.802`μs`|848.222`μs` `0.29%`|842.294`μs` `-0.41%`|
| 2224 |bench_linalg.Linalg.time_op('svd', 'int64')|3.553`ms`|5.943`ms` `67.25%`|3.538`ms` `-0.41%`|
| 2225 |bench_core.UnpackBits.time_unpackbits|8.590`μs`|8.566`μs` `-0.28%`|8.554`μs` `-0.41%`|
| 2226 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'logical_not'>, 1, 2, 'f')|136.089`μs`|135.656`μs` `-0.32%`|135.538`μs` `-0.40%`|
| 2227 |bench_io.Copy.time_cont_assign('complex128')|15.970`μs`|15.985`μs` `0.09%`|15.906`μs` `-0.40%`|
| 2228 |bench_ufunc.UFunc.time_ufunc_types('cos')|7.389`ms`|7.407`ms` `0.24%`|7.359`ms` `-0.40%`|
| 2229 |bench_itemselection.Take.time_contiguous((1000, 2), 'clip', 'int64')|13.267`μs`|14.262`μs` `7.50%`|13.214`μs` `-0.40%`|
| 2230 |bench_ufunc_strides.AVX_cmplx_arithmetic.time_ufunc('add', 2, 'D')|19.801`μs`|20.057`μs` `1.30%`|19.723`μs` `-0.39%`|
| 2231 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 4, 'd')|107.761`μs`|109.100`μs` `1.24%`|107.346`μs` `-0.39%`|
| 2232 |bench_function_base.Sort.time_argsort('merge', 'int16', ('uniform',))|14.603`μs`|15.163`μs` `3.83%`|14.547`μs` `-0.38%`|
| 2233 |bench_itemselection.Take.time_contiguous((1000, 2), 'raise', 'float32')|9.605`μs`|9.717`μs` `1.16%`|9.569`μs` `-0.38%`|
| 2234 |bench_core.CountNonzero.time_count_nonzero(3, 10000, <class 'numpy.int8'>)|4.098`μs`|4.104`μs` `0.14%`|4.083`μs` `-0.37%`|
| 2235 |bench_shape_base.Block2D.time_block2d((32, 32), 'uint16', (4, 4))|127.310`μs`|133.439`μs` `4.81%`|126.837`μs` `-0.37%`|
| 2236 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log1p'>, 2, 1, 'f')|1.066`ms`|1.067`ms` `0.07%`|1.062`ms` `-0.36%`|
| 2237 |bench_core.CorrConv.time_convolve(100000, 100, 'same')|8.919`ms`|9.001`ms` `0.93%`|8.887`ms` `-0.36%`|
| 2238 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('str', 100)|390.257`μs`|391.379`μs` `0.29%`|388.874`μs` `-0.35%`|
| 2239 |bench_core.CountNonzero.time_count_nonzero(2, 10000, <class 'str'>)|1.906`ms`|1.911`ms` `0.26%`|1.900`ms` `-0.35%`|
| 2240 |bench_ma.UFunc.time_scalar(True, True, 10)|21.792`μs`|21.839`μs` `0.22%`|21.715`μs` `-0.35%`|
| 2241 |bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'numpy.int8'>)|1.679`μs`|1.698`μs` `1.14%`|1.673`μs` `-0.35%`|
| 2242 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cosh'>, 4, 1, 'f')|1.202`ms`|1.208`ms` `0.42%`|1.198`ms` `-0.34%`|
| 2243 |bench_scalar.ScalarMath.time_abs('complex128')|1.045`μs`|1.057`μs` `1.13%`|1.042`μs` `-0.34%`|
| 2244 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'ceil'>, 1, 4, 'f')|58.575`μs`|59.923`μs` `2.30%`|58.377`μs` `-0.34%`|
| 2245 |bench_io.CopyTo.time_copyto_8_sparse|79.150`μs`|79.195`μs` `0.06%`|78.884`μs` `-0.34%`|
| 2246 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctanh'>, 1, 1, 'f')|2.143`ms`|2.332`ms` `8.83%`|2.136`ms` `-0.33%`|
| 2247 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 1000000, <class 'object'>)|126.506`ms`|128.745`ms` `1.77%`|126.087`ms` `-0.33%`|
| 2248 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.uint64'>, 43)|23.216`μs`|23.148`μs` `-0.29%`|23.140`μs` `-0.33%`|
| 2249 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 1, 1, 'd')|142.334`μs`|142.687`μs` `0.25%`|141.870`μs` `-0.33%`|
| 2250 |bench_core.CorrConv.time_correlate(100000, 100, 'full')|8.951`ms`|9.173`ms` `2.48%`|8.922`ms` `-0.32%`|
| 2251 |bench_lib.Nan.time_nanmean(200000, 0.1)|1.407`ms`|1.435`ms` `1.97%`|1.403`ms` `-0.32%`|
| 2252 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 1, 'f')|1.979`ms`|2.040`ms` `3.08%`|1.972`ms` `-0.32%`|
| 2253 |bench_ufunc.ArgParsing.time_add_arg_parsing((array(1.), array(2.), out=array(3.), subok=True, where=True))|2.553`μs`|2.785`μs` `9.08%`|2.545`μs` `-0.32%`|
| 2254 |bench_reduce.AddReduceSeparate.time_reduce(0, 'complex256')|5.327`ms`|5.394`ms` `1.24%`|5.311`ms` `-0.32%`|
| 2255 |bench_scalar.ScalarMath.time_addition('complex128')|907.314`ns`|912.341`ns` `0.55%`|904.556`ns` `-0.30%`|
| 2256 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'negative'>, 4, 4, 'f')|77.405`μs`|77.803`μs` `0.51%`|77.172`μs` `-0.30%`|
| 2257 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log2'>, 4, 2, 'd')|850.533`μs`|861.085`μs` `1.24%`|848.079`μs` `-0.29%`|
| 2258 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 1, 'f')|939.973`μs`|938.925`μs` `-0.11%`|937.342`μs` `-0.28%`|
| 2259 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int32'>, 8)|14.191`μs`|14.558`μs` `2.59%`|14.152`μs` `-0.28%`|
| 2260 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'cos'>, 1, 2, 'f')|583.613`μs`|585.811`μs` `0.38%`|582.033`μs` `-0.27%`|
| 2261 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'sin'>, 4, 2, 'd')|1.111`ms`|1.793`ms` `61.48%`|1.108`ms` `-0.27%`|
| 2262 |bench_core.CorrConv.time_correlate(100000, 10000, 'same')|1.027`s`|1.030`s` `0.27%`|1.024`s` `-0.27%`|
| 2263 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 4, 2, 'f')|867.242`μs`|897.550`μs` `3.49%`|864.970`μs` `-0.26%`|
| 2264 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'log10'>, 1, 4, 'f')|890.786`μs`|894.050`μs` `0.37%`|888.470`μs` `-0.26%`|
| 2265 |bench_ma.Concatenate.time_it('masked', 2)|78.223`μs`|78.102`μs` `-0.15%`|78.023`μs` `-0.26%`|
| 2266 |bench_random.Randint_dtype.time_randint_fast('uint8')|165.027`μs`|165.923`μs` `0.54%`|164.612`μs` `-0.25%`|
| 2267 |bench_indexing.Indexing.time_op('indexes_rand_', 'np.ix_(I, I)', '=1')|1.607`ms`|1.721`ms` `7.13%`|1.603`ms` `-0.25%`|
| 2268 |bench_core.CountNonzero.time_count_nonzero_axis(1, 100, <class 'numpy.int32'>)|18.427`μs`|18.763`μs` `1.82%`|18.381`μs` `-0.25%`|
| 2269 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 2, 4, 'f')|64.351`μs`|65.464`μs` `1.73%`|64.192`μs` `-0.25%`|
| 2270 |bench_records.Records.time_fromarrays_w_dtype|89.633`ms`|90.054`ms` `0.47%`|89.411`ms` `-0.25%`|
| 2271 |bench_core.CorrConv.time_convolve(1000, 10000, 'same')|10.052`ms`|10.063`ms` `0.11%`|10.028`ms` `-0.24%`|
| 2272 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rad2deg'>, 2, 1, 'd')|147.002`μs`|148.717`μs` `1.17%`|146.657`μs` `-0.24%`|
| 2273 |bench_core.CountNonzero.time_count_nonzero(2, 1000000, <class 'object'>)|40.811`ms`|40.941`ms` `0.32%`|40.715`ms` `-0.23%`|
| 2274 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'trunc'>, 2, 4, 'd')|123.904`μs`|124.031`μs` `0.10%`|123.616`μs` `-0.23%`|
| 2275 |bench_core.CorrConv.time_correlate(100000, 1000, 'valid')|101.880`ms`|102.826`ms` `0.93%`|101.661`ms` `-0.21%`|
| 2276 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'conjugate'> (0), 1, 1, 'd')|48.869`μs`|48.823`μs` `-0.09%`|48.765`μs` `-0.21%`|
| 2277 |bench_lib.Nan.time_nanmedian(200000, 90.0)|3.339`ms`|3.471`ms` `3.96%`|3.332`ms` `-0.21%`|
| 2278 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'rint'>, 1, 4, 'f')|58.258`μs`|58.240`μs` `-0.03%`|58.141`μs` `-0.20%`|
| 2279 |bench_linalg.Eindot.time_dot_a_b|38.287`ms`|43.386`ms` `13.32%`|38.211`ms` `-0.20%`|
| 2280 |bench_io.LoadtxtCSVStructured.time_loadtxt_csv_struct_dtype|15.029`ms`|15.161`ms` `0.88%`|15.000`ms` `-0.19%`|
| 2281 |bench_itemselection.Take.time_contiguous((1000, 1), 'clip', 'int16')|5.009`μs`|5.025`μs` `0.33%`|5.000`μs` `-0.19%`|
| 2282 |bench_function_base.Sort.time_argsort('heap', 'int16', ('sorted_block', 1000))|691.239`μs`|700.707`μs` `1.37%`|689.973`μs` `-0.18%`|
| 2283 |bench_itemselection.Take.time_contiguous((1000, 1), 'raise', 'complex64')|9.555`μs`|9.657`μs` `1.08%`|9.539`μs` `-0.17%`|
| 2284 |bench_ufunc.CustomScalarFloorDivideInt.time_floor_divide_int(<class 'numpy.int64'>, 43)|34.350`μs`|45.584`μs` `32.70%`|34.298`μs` `-0.15%`|
| 2285 |bench_core.CountNonzero.time_count_nonzero_axis(1, 10000, <class 'numpy.int16'>)|44.514`μs`|45.358`μs` `1.90%`|44.449`μs` `-0.15%`|
| 2286 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 2, 2, 'f')|2.000`ms`|2.005`ms` `0.28%`|1.997`ms` `-0.14%`|
| 2287 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'square'>, 1, 1, 'f')|20.534`μs`|20.524`μs` `-0.05%`|20.505`μs` `-0.14%`|
| 2288 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'degrees'>, 2, 2, 'f')|143.328`μs`|143.803`μs` `0.33%`|143.134`μs` `-0.14%`|
| 2289 |bench_lib.Nan.time_nancumsum(200, 90.0)|30.885`μs`|31.431`μs` `1.77%`|30.844`μs` `-0.13%`|
| 2290 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('reciprocal', 1, 'F')|27.704`μs`|70.567`μs` `154.72%`|27.667`μs` `-0.13%`|
| 2291 |bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'object'>)|61.140`ms`|61.168`ms` `0.05%`|61.060`ms` `-0.13%`|
| 2292 |bench_lib.Nan.time_nanmax(200, 2.0)|23.156`μs`|23.342`μs` `0.81%`|23.127`μs` `-0.13%`|
| 2293 |bench_core.CountNonzero.time_count_nonzero_multi_axis(2, 1000000, <class 'bool'>)|1.623`ms`|1.640`ms` `1.05%`|1.621`ms` `-0.12%`|
| 2294 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arctan'>, 4, 1, 'f')|1.093`ms`|1.112`ms` `1.65%`|1.092`ms` `-0.12%`|
| 2295 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('square', 2, 'D')|15.979`μs`|24.881`μs` `55.71%`|15.960`μs` `-0.12%`|
| 2296 |bench_core.CountNonzero.time_count_nonzero_multi_axis(3, 100, <class 'object'>)|58.224`μs`|59.444`μs` `2.10%`|58.157`μs` `-0.12%`|
| 2297 |bench_core.CountNonzero.time_count_nonzero(2, 100, <class 'numpy.int32'>)|1.678`μs`|1.691`μs` `0.80%`|1.676`μs` `-0.11%`|
| 2298 |bench_ufunc.CustomScalar.time_divide_scalar2_inplace(<class 'numpy.float64'>)|21.615`μs`|35.770`μs` `65.49%`|21.591`μs` `-0.11%`|
| 2299 |bench_ufunc.UFunc.time_ufunc_types('arcsin')|6.364`ms`|6.475`ms` `1.74%`|6.357`ms` `-0.11%`|
| 2300 |bench_io.LoadtxtCSVdtypes.time_loadtxt_dtypes_csv('str', 10000)|34.748`ms`|34.766`ms` `0.05%`|34.712`ms` `-0.10%`|
| 2301 |bench_reduce.AddReduceSeparate.time_reduce(1, 'float64')|335.918`μs`|337.230`μs` `0.39%`|335.577`μs` `-0.10%`|
| 2302 |bench_function_base.Sort.time_sort('heap', 'int16', ('random',))|589.217`μs`|596.089`μs` `1.17%`|588.644`μs` `-0.10%`|
| 2303 |bench_core.CountNonzero.time_count_nonzero_axis(1, 1000000, <class 'numpy.int8'>)|1.296`ms`|1.307`ms` `0.85%`|1.295`ms` `-0.10%`|
| 2304 |bench_shape_base.Block2D.time_block2d((64, 64), 'uint64', (2, 2))|96.057`μs`|95.992`μs` `-0.07%`|95.974`μs` `-0.09%`|
| 2305 |bench_core.CountNonzero.time_count_nonzero_axis(2, 1000000, <class 'object'>)|252.893`ms`|259.428`ms` `2.58%`|252.684`ms` `-0.08%`|
| 2306 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 4, 4, 'd')|1.650`ms`|1.662`ms` `0.70%`|1.649`ms` `-0.08%`|
| 2307 |bench_core.CorrConv.time_convolve(100000, 10000, 'full')|1.042`s`|1.067`s` `2.39%`|1.041`s` `-0.08%`|
| 2308 |bench_ufunc_strides.AVX_cmplx_funcs.time_ufunc('absolute', 2, 'D')|48.613`μs`|49.148`μs` `1.10%`|48.577`μs` `-0.07%`|
| 2309 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'fabs'>, 2, 1, 'f')|140.874`μs`|141.271`μs` `0.28%`|140.771`μs` `-0.07%`|
| 2310 |bench_io.Savez.time_vb_savez_squares|333.178`ms`|367.779`ms` `10.39%`|332.937`ms` `-0.07%`|
| 2311 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccos'>, 2, 2, 'd')|1.498`ms`|1.505`ms` `0.47%`|1.497`ms` `-0.06%`|
| 2312 |bench_ufunc.UFunc.time_ufunc_types('arcsinh')|5.639`ms`|5.753`ms` `2.03%`|5.636`ms` `-0.05%`|
| 2313 |bench_ufunc_strides.AVX_UFunc_log.time_log(1, 'f')|48.706`μs`|48.779`μs` `0.15%`|48.681`μs` `-0.05%`|
| 2314 |bench_core.VarComplex.time_var(10000000)|79.661`ms`|85.423`ms` `7.23%`|79.625`ms` `-0.05%`|
| 2315 |bench_core.CorrConv.time_convolve(1000, 1000, 'same')|782.815`μs`|795.315`μs` `1.60%`|782.472`μs` `-0.04%`|
| 2316 |bench_core.CountNonzero.time_count_nonzero(3, 100, <class 'numpy.int16'>)|1.662`μs`|1.713`μs` `3.10%`|1.661`μs` `-0.04%`|
| 2317 |bench_lib.Nan.time_nanargmax(200, 0)|53.333`μs`|53.503`μs` `0.32%`|53.312`μs` `-0.04%`|
| 2318 |bench_io.LoadtxtReadUint64Integers.time_read_uint64(550)|197.287`μs`|199.738`μs` `1.24%`|197.223`μs` `-0.03%`|
| 2319 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'arccosh'>, 1, 2, 'd')|2.274`ms`|2.931`ms` `28.92%`|2.273`ms` `-0.03%`|
| 2320 |bench_core.CountNonzero.time_count_nonzero(3, 1000000, <class 'str'>)|289.129`ms`|299.788`ms` `3.69%`|289.085`ms` `-0.02%`|
| 2321 |bench_function_base.Sort.time_argsort('quick', 'int16', ('reversed',))|103.919`μs`|104.264`μs` `0.33%`|103.904`μs` `-0.02%`|
| 2322 |bench_core.CountNonzero.time_count_nonzero_multi_axis(1, 100, <class 'numpy.int16'>)|19.515`μs`|20.345`μs` `4.25%`|19.514`μs` `-0.00%`|
| 2323 |bench_ufunc_strides.Unary.time_ufunc(<ufunc 'exp2'>, 2, 1, 'f')|344.778`μs`|349.303`μs` `1.31%`|344.770`μs` `-0.00%`|

