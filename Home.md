Welcome to the js-test-benchmark wiki!

```
node ./testCaseFactory/createCase.js 30 10 100
"test-ben": "hyperfine.exe --warmup 1 --runs 2 \"pnpm run test:vmThreads\" \"pnpm run test:threads\" \"pnpm run test:forks\" \"pnpm run test:vmForks\""

```

Summary
  pnpm run test:vmThreads ran
    1.19 ± 0.20 times faster than pnpm run test:vmForks
    1.35 ± 0.24 times faster than pnpm run test:threads
    1.80 ± 0.57 times faster than pnpm run test:forks