Initial trials were made in the following:
* put the threads in constant sleep. Too slow (3s per keyword)
* to adjust sleep duration dynamically (success = faster / failure = slower). Once 429 error is reached, waiting several minutes does not enable to continue. Restarting the app is faster.
* to parse via a Proxy service, instead of Google sending a 429 error, our proxy is the one sending it

Current application is simply disposing the HttpClient whenever a 429 error is received. 
This enable to reach 600+ parsing at fast pace (single thread).

Space for improvement: enable multiple threads using different proxy providers. 