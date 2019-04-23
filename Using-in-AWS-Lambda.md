Examples of using this middleware in AWS Lambda.

# Notes

Running [setTimeout()](https://developer.mozilla.org/en-US/docs/Web/API/WindowOrWorkerGlobalScope/setTimeout) and similar functions makes a lambda wait for them. Generally, it means that we cannot use open-ended timeouts hoping that it will be eventually terminated. It prevents from using `utils/renewableAccessToken` from being used in AWS Lambda. Use `utils/lazyAccessToken` instead.