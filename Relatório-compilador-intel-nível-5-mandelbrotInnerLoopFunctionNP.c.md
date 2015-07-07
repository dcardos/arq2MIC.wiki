    Repoeport from: Interprocedural optimizations [ipo]

  WHOLE PROGRAM (SAFE) [EITHER METHOD]: false
  WHOLE PROGRAM (SEEN) [TABLE METHOD]: true
  WHOLE PROGRAM (READ) [OBJECT READER METHOD]: false

INLINING OPTION VALUES:
  -inline-factor: 100
  -inline-min-size: 30
  -inline-max-size: 230
  -inline-max-total-size: 2000
  -inline-max-per-routine: 10000
  -inline-max-per-compile: 500000

In the inlining report below:
   "sz" refers to the "size" of the routine. The smaller a routine's size,
      the more likely it is to be inlined.
   "isz" refers to the "inlined size" of the routine. This is the amount
      the calling routine will grow if the called routine is inlined into it.
      The compiler generally limits the amount a routine can grow by having
      routines inlined into it.

Begin optimization report for: main()

    Report from: Interprocedural optimizations [ipo]

INLINE REPORT: (main()) [1/3=33.3%] mandelbrotInnerLoopFunctionNP.c(91,1)
  -> EXTERN: (96,50) malloc(unsigned long)
  -> EXTERN: (97,50) malloc(unsigned long)
  -> EXTERN: (98,50) malloc(unsigned long)
  -> INLINE: (106,14) innerLoop(unsigned char *, unsigned char *, unsigned char *) (isz = 90) (sz = 99)


    Report from: Loop nest, Vector & Auto-parallelization optimizations [loop, vec, par]


LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(101,9)
   remark #25096: Loop Interchange not done due to: Imperfect Loop Nest (Either at Source or due to other Compiler Transformations)
   remark #25452: Original Order found to be proper, but by a close margin
   remark #25084: Preprocess Loopnests: Moving Out Store    [ mandelbrotInnerLoopFunctionNP.c(101,27) ]
   remark #15541: outer loop was not auto-vectorized: consider using SIMD directive

   LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(57,5) inlined into mandelbrotInnerLoopFunctionNP.c(106,14)
      remark #25084: Preprocess Loopnests: Moving Out Store    [ mandelbrotInnerLoopFunctionNP.c(59,9) ]
      remark #25096: Loop Interchange not done due to: Imperfect Loop Nest (Either at Source or due to other Compiler Transformations)
      remark #25452: Original Order found to be proper, but by a close margin
      remark #25084: Preprocess Loopnests: Moving Out Store    [ mandelbrotInnerLoopFunctionNP.c(57,23) ]
      remark #15541: outer loop was not auto-vectorized: consider using SIMD directive

      LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(66,9) inlined into mandelbrotInnerLoopFunctionNP.c(106,14)
         remark #15520: loop was not vectorized: loop with early exits cannot be vectorized unless it meets search loop idiom criteria
      LOOP END
   LOOP END
LOOP END
===========================================================================

  WHOLE PROGRAM (SAFE) [EITHER METHOD]: false
  WHOLE PROGRAM (SEEN) [TABLE METHOD]: true
  WHOLE PROGRAM (READ) [OBJECT READER METHOD]: false

INLINING OPTION VALUES:
  -inline-factor: 100
  -inline-min-size: 30
  -inline-max-size: 230
  -inline-max-total-size: 2000
  -inline-max-per-routine: 10000
  -inline-max-per-compile: 500000

In the inlining report below:
   "sz" refers to the "size" of the routine. The smaller a routine's size,
      the more likely it is to be inlined.
   "isz" refers to the "inlined size" of the routine. This is the amount
      the calling routine will grow if the called routine is inlined into it.
      The compiler generally limits the amount a routine can grow by having
      routines inlined into it.

Begin optimization report for: main()

    Report from: Interprocedural optimizations [ipo]

INLINE REPORT: (main()) [1/3=33.3%] mandelbrotInnerLoopFunctionNP.c(91,1)
  -> EXTERN: (96,50) malloc(unsigned long)
  -> EXTERN: (97,50) malloc(unsigned long)
  -> EXTERN: (98,50) malloc(unsigned long)
  -> INLINE: (106,14) innerLoop(unsigned char *, unsigned char *, unsigned char *) (isz = 90) (sz = 99)


    Report from: Loop nest, Vector & Auto-parallelization optimizations [loop, vec, par]


LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(101,9)
   remark #25096: Loop Interchange not done due to: Imperfect Loop Nest (Either at Source or due to other Compiler Transformations)
   remark #25452: Original Order found to be proper, but by a close margin
   remark #25084: Preprocess Loopnests: Moving Out Store    [ mandelbrotInnerLoopFunctionNP.c(101,27) ]
   remark #15541: outer loop was not auto-vectorized: consider using SIMD directive

   LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(57,5) inlined into mandelbrotInnerLoopFunctionNP.c(106,14)
      remark #25084: Preprocess Loopnests: Moving Out Store    [ mandelbrotInnerLoopFunctionNP.c(59,9) ]
      remark #25096: Loop Interchange not done due to: Imperfect Loop Nest (Either at Source or due to other Compiler Transformations)
      remark #25452: Original Order found to be proper, but by a close margin
      remark #25084: Preprocess Loopnests: Moving Out Store    [ mandelbrotInnerLoopFunctionNP.c(57,23) ]
      remark #15541: outer loop was not auto-vectorized: consider using SIMD directive

      LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(66,9) inlined into mandelbrotInnerLoopFunctionNP.c(106,14)
         remark #15520: loop was not vectorized: loop with early exits cannot be vectorized unless it meets search loop idiom criteria
      LOOP END
   LOOP END
LOOP END
===========================================================================
Begin optimization report for: persistent(unsigned char *, unsigned char *, unsigned char *)

    Report from: Interprocedural optimizations [ipo]

INLINE REPORT: (persistent(unsigned char *, unsigned char *, unsigned char *)) [2/3=66.7%] mandelbrotInnerLoopFunctionNP.c(37,1)
  -> EXTERN: (40,9) fopen(const char *__restrict__, const char *__restrict__)
  -> EXTERN: (41,5) fprintf(FILE *__restrict__, const char *__restrict__, ...)
  -> EXTERN: (45,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
  -> EXTERN: (46,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
  -> EXTERN: (47,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
  -> EXTERN: (49,5) fclose(FILE *)


    Report from: Loop nest, Vector & Auto-parallelization optimizations [loop, vec, par]


LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(43,5)
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotInnerLoopFunctionNP.c(45,9) ]
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotInnerLoopFunctionNP.c(46,9) ]
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotInnerLoopFunctionNP.c(47,9) ]
   remark #15344: loop was not vectorized: vector dependence prevents vectorization
   remark #15346: vector dependence: assumed OUTPUT dependence between  line 45 and  line 47
   remark #15346: vector dependence: assumed OUTPUT dependence between  line 47 and  line 45
LOOP END
===========================================================================

Begin optimization report for: innerLoop(unsigned char *, unsigned char *, unsigned char *)

    Report from: Interprocedural optimizations [ipo]

INLINE REPORT: (innerLoop(unsigned char *, unsigned char *, unsigned char *)) [3/3=100.0%] mandelbrotInnerLoopFunctionNP.c(52,78)


    Report from: Loop nest, Vector & Auto-parallelization optimizations [loop, vec, par]


LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(57,5)
   remark #25084: Preprocess Loopnests: Moving Out Store    [ mandelbrotInnerLoopFunctionNP.c(59,9) ]
   remark #25096: Loop Interchange not done due to: Imperfect Loop Nest (Either at Source or due to other Compiler Transformations)
   remark #25452: Original Order found to be proper, but by a close margin
   remark #25084: Preprocess Loopnests: Moving Out Store    [ mandelbrotInnerLoopFunctionNP.c(57,23) ]
   remark #15541: outer loop was not auto-vectorized: consider using SIMD directive

   LOOP BEGIN at mandelbrotInnerLoopFunctionNP.c(66,9)
      remark #15520: loop was not vectorized: loop with early exits cannot be vectorized unless it meets search loop idiom criteria
   LOOP END
LOOP END
===========================================================================
