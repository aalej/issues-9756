# Repro for issue 8756

## Versions

firebase-tools: v15.3.1

## Steps to reproduce

1. Run `firebase emulators:start --project demo-project`
2. Go to `./dataconnect/example/mutations.gql`, run `TransactionTestPopulated`
3. Request hangs indefinitely

<img src="./images/15_3_1-hang.png" />

## Notes

When using 15.2.1, the issue does not occur

1. Run `firebase emulators:start --project demo-project`
2. Go to `./dataconnect/example/mutations.gql`, run `TransactionTestPopulated`
3. Request completes without issues

<img src="./images/15_2_1-ok.png" />
