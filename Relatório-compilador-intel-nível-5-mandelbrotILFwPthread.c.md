   Report from: Interprocedural optimizations [ipo]

  WHOLE PROGRAM (SAFE) [EITHER METHOD]: false
  WHOLE PROGRAM (SEEN) [TABLE METHOD]: false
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

Begin optimization report for: main(int, char **)

    Report from: Interprocedural optimizations [ipo]

INLINE REPORT: (main(int, char **)) [1/4=25.0%] mandelbrotILFwPthread.c(138,1)
  -> EXTERN: (149,9) printf(const char *__restrict__, ...)
  -> INLINE (MANUAL): (151,20) atoi(const char *) (isz = 4) (sz = 11)
    -> EXTERN: /usr/include/stdlib.h:(280,16) strtol(const char *__restrict__, char **__restrict__, int)
  -> EXTERN: (152,9) printf(const char *__restrict__, ...)
  -> EXTERN: (155,9) printf(const char *__restrict__, ...)
  -> EXTERN: (156,9) exit(int)
  -> EXTERN: (159,46) malloc(size_t)
  -> EXTERN: (160,46) malloc(size_t)
  -> EXTERN: (161,46) malloc(size_t)
  -> EXTERN: (162,32) malloc(size_t)
  -> EXTERN: (166,39) malloc(size_t)
  -> EXTERN: (169,5) pthread_attr_init(pthread_attr_t *)
  -> EXTERN: (170,5) pthread_attr_setdetachstate(pthread_attr_t *, int)
  -> EXTERN: (193,14) pthread_create(pthread_t *__restrict__, const pthread_attr_t *__restrict__, void *(*)(void *), void *__restrict__)
  -> EXTERN: (196,13) printf(const char *__restrict__, ...)
  -> EXTERN: (197,13) exit(int)
  -> EXTERN: (210,10) pthread_create(pthread_t *__restrict__, const pthread_attr_t *__restrict__, void *(*)(void *), void *__restrict__)
  -> EXTERN: (213,9) printf(const char *__restrict__, ...)
  -> EXTERN: (214,9) exit(int)
  -> EXTERN: (218,5) pthread_attr_destroy(pthread_attr_t *)
  -> EXTERN: (220,14) pthread_join(pthread_t, void **)
  -> EXTERN: (222,13) printf(const char *__restrict__, ...)
  -> EXTERN: (223,13) exit(int)
  -> INLINE: (231,5) persistent(unsigned char *, unsigned char *, unsigned char *) (isz = 51) (sz = 60)
    -> EXTERN: (62,9) fopen(const char *__restrict__, const char *__restrict__)
    -> EXTERN: (63,5) fprintf(FILE *__restrict__, const char *__restrict__, ...)
    -> EXTERN: (67,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
    -> EXTERN: (68,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
    -> EXTERN: (69,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
    -> EXTERN: (71,5) fclose(FILE *)
  -> EXTERN: (233,5) free(void *)
  -> EXTERN: (233,5) free(void *)
  -> EXTERN: (234,5) free(void *)
  -> EXTERN: (235,5) free(void *)
  -> EXTERN: (236,5) free(void *)
  -> EXTERN: (237,5) free(void *)
  -> EXTERN: (240,5) pthread_exit(void *)


    Report from: Loop nest, Vector & Auto-parallelization optimizations [loop, vec, par]


LOOP BEGIN at mandelbrotILFwPthread.c(184,5)
   remark #15520: loop was not vectorized: loop with early exits cannot be vectorized unless it meets search loop idiom criteria
LOOP END

LOOP BEGIN at mandelbrotILFwPthread.c(219,5)
   remark #15520: loop was not vectorized: loop with early exits cannot be vectorized unless it meets search loop idiom criteria
LOOP END

LOOP BEGIN at mandelbrotILFwPthread.c(65,5) inlined into mandelbrotILFwPthread.c(231,5)
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotILFwPthread.c(67,9) ]
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotILFwPthread.c(68,9) ]
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotILFwPthread.c(69,9) ]
   remark #15344: loop was not vectorized: vector dependence prevents vectorization
   remark #15346: vector dependence: assumed OUTPUT dependence between  line 67 and  line 69
   remark #15346: vector dependence: assumed OUTPUT dependence between  line 69 and  line 67
LOOP END
===========================================================================

Begin optimization report for: persistent(unsigned char *, unsigned char *, unsigned char *)

    Report from: Interprocedural optimizations [ipo]

INLINE REPORT: (persistent(unsigned char *, unsigned char *, unsigned char *)) [3/4=75.0%] mandelbrotILFwPthread.c(59,1)
  -> EXTERN: (62,9) fopen(const char *__restrict__, const char *__restrict__)
  -> EXTERN: (63,5) fprintf(FILE *__restrict__, const char *__restrict__, ...)
  -> EXTERN: (67,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
  -> EXTERN: (68,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
  -> EXTERN: (69,9) fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__)
  -> EXTERN: (71,5) fclose(FILE *)


    Report from: Loop nest, Vector & Auto-parallelization optimizations [loop, vec, par]


LOOP BEGIN at mandelbrotILFwPthread.c(65,5)
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotILFwPthread.c(67,9) ]
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotILFwPthread.c(68,9) ]
   remark #15382: vectorization support: call to function fwrite(const void *__restrict__, size_t, size_t, FILE *__restrict__) cannot be vectorized   [ mandelbrotILFwPthread.c(69,9) ]
   remark #15344: loop was not vectorized: vector dependence prevents vectorization
   remark #15346: vector dependence: assumed OUTPUT dependence between  line 67 and  line 69
   remark #15346: vector dependence: assumed OUTPUT dependence between  line 69 and  line 67
LOOP END
===========================================================================

Begin optimization report for: innerLoop(void *)

    Report from: Interprocedural optimizations [ipo]

INLINE REPORT: (innerLoop(void *)) [4/4=100.0%] mandelbrotILFwPthread.c(74,33)
  -> EXTERN: (133,5) pthread_exit(void *)


    Report from: Loop nest, Vector & Auto-parallelization optimizations [loop, vec, par]


LOOP BEGIN at mandelbrotILFwPthread.c(93,5)
   remark #25096: Loop Interchange not done due to: Imperfect Loop Nest (Either at Source or due to other Compiler Transformations)
   remark #25452: Original Order found to be proper, but by a close margin
   remark #15541: outer loop was not auto-vectorized: consider using SIMD directive

   LOOP BEGIN at mandelbrotILFwPthread.c(99,9)
      remark #25096: Loop Interchange not done due to: Imperfect Loop Nest (Either at Source or due to other Compiler Transformations)
      remark #25452: Original Order found to be proper, but by a close margin
      remark #15541: outer loop was not auto-vectorized: consider using SIMD directive

      LOOP BEGIN at mandelbrotILFwPthread.c(108,13)
         remark #15520: loop was not vectorized: loop with early exits cannot be vectorized unless it meets search loop idiom criteria
      LOOP END
   LOOP END
LOOP END
===========================================================================