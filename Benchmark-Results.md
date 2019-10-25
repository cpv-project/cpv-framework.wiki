# 2019-10-25

benchmark environment:

- 4 core middle end vps, cpu model unknown
- ubuntu 18.04.3, kernel 5.0.0-25-generic, somaxconn 65535

result is taken the best of 3.

## seastar httpd

- git-version: 0daad306994dd71e608377ee5c6d9d3605ead4e0 (20191017)
- reactor: epoll

``` text
taskset -c 0 ./a.out --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000
```

``` text
Running 3m test @ http://127.0.0.1:10000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.00ms  248.36us  13.06ms   89.92%
    Req/Sec    49.59k   582.18    53.80k    74.00%
  Latency Distribution
     50%    0.94ms
     75%    0.96ms
     90%    1.12ms
     99%    1.91ms
  17769909 requests in 3.00m, 2.18GB read
Requests/sec:  98720.34
Transfer/sec:     12.43MB
```

``` text
taskset -c 0 ./a.out --task-quota-ms=20 --smp=1 --reactor-backend=epoll
laskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000
```

``` text
Running 3m test @ http://127.0.0.1:10000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   123.70ms    1.94ms 147.22ms   97.26%
    Req/Sec    40.59k     1.22k   44.78k    76.45%
  Latency Distribution
     50%  123.76ms
     75%  124.11ms
     90%  124.71ms
     99%  125.80ms
  14521386 requests in 3.00m, 1.79GB read
Requests/sec:  80641.12
Transfer/sec:     10.15MB
```

``` text
taskset -c 0 ./a.out --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000
```

``` text
Running 3m test @ http://127.0.0.1:10000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   252.37ms    9.28ms 275.61ms   99.44%
    Req/Sec    39.75k     8.31k   76.99k    68.87%
  Latency Distribution
     50%  253.19ms
     75%  253.92ms
     90%  254.54ms
     99%  255.77ms
  13529852 requests in 3.00m, 1.66GB read
Requests/sec:  75135.23
Transfer/sec:      9.46MB
```

``` text
taskset -c 0,1 ./a.out --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000
```

``` text
Running 3m test @ http://127.0.0.1:10000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   511.60us  272.58us  16.18ms   98.58%
    Req/Sec    94.14k     1.93k  105.34k    92.39%
  Latency Distribution
     50%  576.00us
     75%  648.00us
     90%  679.00us
     99%  790.00us
  33721807 requests in 3.00m, 4.15GB read
Requests/sec: 187323.95
Transfer/sec:     23.58MB
```

``` text
taskset -c 0,1 ./a.out --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000
```

``` text
Running 3m test @ http://127.0.0.1:10000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    63.97ms    3.08ms 113.53ms   78.13%
    Req/Sec    69.93k     1.90k   76.78k    71.04%
  Latency Distribution
     50%   63.60ms
     75%   65.13ms
     90%   68.86ms
     99%   71.93ms
  25032717 requests in 3.00m, 3.08GB read
Requests/sec: 138997.48
Transfer/sec:     17.50MB
```

``` text
taskset -c 0,1 ./a.out --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000
```

``` text
Running 3m test @ http://127.0.0.1:10000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   139.23ms    9.45ms 245.50ms   70.43%
    Req/Sec    64.21k     2.45k   94.88k    75.00%
  Latency Distribution
     50%  142.54ms
     75%  145.65ms
     90%  147.94ms
     99%  151.54ms
  21825143 requests in 3.00m, 2.68GB read
Requests/sec: 121203.18
Transfer/sec:     15.26MB
```

## actix-web

- version: 1.0.8 (20190925)
- reactor: epoll (mio and tokio doesn't support aio, and I didn't use tokio-linux-aio)
- logging and cookie middlewares are removed, and custom simple handler is added

``` text
fn hello_world() -> HttpResponse {
    HttpResponse::Ok()
        .content_type("text/plain")
        .body("Hello World!")
}
service(web::resource("/hello").route(web::get().to(hello_world)))
```

``` text
taskset -c 0 ./basics
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello
```

``` text
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.42ms   75.77us  14.03ms   96.61%
    Req/Sec    35.20k   475.82    37.31k    76.72%
  Latency Distribution
     50%    1.42ms
     75%    1.45ms
     90%    1.47ms
     99%    1.52ms
  12608074 requests in 3.00m, 1.34GB read
Requests/sec:  70044.36
Transfer/sec:      7.62MB
```

``` text
taskset -c 0 ./basics
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello
```

``` text
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   154.00ms    4.80ms 291.13ms   96.09%
    Req/Sec    32.60k     2.73k   39.51k    68.35%
  Latency Distribution
     50%  153.42ms
     75%  154.37ms
     90%  155.41ms
     99%  169.06ms
  11668019 requests in 3.00m, 1.24GB read
Requests/sec:  64791.17
Transfer/sec:      7.04MB
```

``` text
taskset -c 0 ./basics
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello
```

``` text
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   312.63ms   13.65ms 477.90ms   97.81%
    Req/Sec    32.11k    10.01k   70.07k    75.20%
  Latency Distribution
     50%  313.00ms
     75%  315.61ms
     90%  318.93ms
     99%  330.88ms
  10929665 requests in 3.00m, 1.16GB read
Requests/sec:  60714.15
Transfer/sec:      6.60MB
```

``` text
taskset -c 0,1 ./basics
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello
```

``` text
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   731.17us  156.76us  16.53ms   99.60%
    Req/Sec    68.62k     1.03k   88.24k    97.39%
  Latency Distribution
     50%  726.00us
     75%  736.00us
     90%  746.00us
     99%  777.00us
  24587754 requests in 3.00m, 2.61GB read
Requests/sec: 136587.49
Transfer/sec:     14.85MB
```

``` text
taskset -c 0,1 ./basics
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello
```

``` text
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    79.86ms    1.88ms 186.81ms   93.19%
    Req/Sec    62.78k     2.55k   69.68k    74.78%
  Latency Distribution
     50%   79.82ms
     75%   80.38ms
     90%   80.92ms
     99%   86.35ms
  22463862 requests in 3.00m, 2.39GB read
Requests/sec: 124748.53
Transfer/sec:     13.56MB
```

``` text
taskset -c 0,1 ./basics
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello
```

``` text
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   160.30ms    5.71ms 203.59ms   92.80%
    Req/Sec    62.55k     2.39k   91.72k    76.53%
  Latency Distribution
     50%  160.00ms
     75%  161.45ms
     90%  162.89ms
     99%  170.85ms
  21286947 requests in 3.00m, 2.26GB read
Requests/sec: 118195.03
Transfer/sec:     12.85MB
```

# Asp.NET Core

- version: 3.0.0 (2019-09-23)
- reactor: epoll
- build: dotnet build -c Release
- update appsettings.json: set Logging.LogLevel.Default to Warning
- before execute: export ASPNETCORE_ENVIRONMENT=Production

``` text
taskset -c 0 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000
```

``` text
Running 3m test @ http://127.0.0.1:5000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.63ms    2.10ms 119.86ms   98.08%
    Req/Sec    19.63k     1.84k   21.36k    87.69%
  Latency Distribution
     50%    2.43ms
     75%    2.48ms
     90%    3.12ms
     99%    4.88ms
  7029301 requests in 3.00m, 824.55MB read
Requests/sec:  39047.94
Transfer/sec:      4.58MB
```

``` text
taskset -c 0 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000
```

``` text
Running 3m test @ http://127.0.0.1:5000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   845.74ms    4.19s   46.62s    97.77%
    Req/Sec    16.14k     8.75k   44.14k    64.00%
  Latency Distribution
     50%  266.31ms
     75%  304.72ms
     90%  339.19ms
     99%   28.11s 
  5756128 requests in 3.00m, 675.20MB read
  Socket errors: connect 0, read 1473, write 0, timeout 0
Requests/sec:  31961.30
Transfer/sec:      3.75MB
```

``` text
taskset -c 0 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000
```

``` text
Running 3m test @ http://127.0.0.1:5000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   786.51ms    3.20s    1.01m    99.20%
    Req/Sec    17.05k    14.93k   68.38k    70.69%
  Latency Distribution
     50%  537.84ms
     75%  568.92ms
     90%  609.28ms
     99%  856.98ms
  5180774 requests in 3.00m, 607.71MB read
Requests/sec:  28769.56
Transfer/sec:      3.37MB
```

``` text
taskset -c 0,1 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000
```

``` text
Running 3m test @ http://127.0.0.1:5000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.58ms    1.78ms  76.49ms   96.15%
    Req/Sec    37.24k     1.97k   53.58k    95.14%
  Latency Distribution
     50%    1.31ms
     75%    1.41ms
     90%    1.56ms
     99%   10.98ms
  13338610 requests in 3.00m, 1.53GB read
Requests/sec:  74091.05
Transfer/sec:      8.69MB
```

``` text
taskset -c 0,1 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000
```

``` text
Running 3m test @ http://127.0.0.1:5000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   262.32ms    1.14s   21.15s    98.87%
    Req/Sec    31.00k     9.43k   56.53k    68.07%
  Latency Distribution
     50%  155.70ms
     75%  177.60ms
     90%  200.06ms
     99%    2.76s
  11089468 requests in 3.00m, 1.27GB read
Requests/sec:  61592.10
Transfer/sec:      7.22MB
```

``` text
taskset -c 0,1 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000
```

``` text
Running 3m test @ http://127.0.0.1:5000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   348.30ms  459.87ms  16.46s    99.64%
    Req/Sec    30.90k    15.06k   73.64k    65.08%
  Latency Distribution
     50%  318.66ms
     75%  360.59ms
     90%  401.39ms
     99%  475.34ms
  10410531 requests in 3.00m, 1.19GB read
Requests/sec:  57825.37
Transfer/sec:      6.78MB
```

## cpv-framework

- version: 0.1 (2019-10-21)
- reactor: epoll

``` text
taskset -c 0 ../build/cpvframework-tmp-release/CPVFrameworkTmp --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000
```

``` text
Running 3m test @ http://127.0.0.1:8000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.10ms  162.10us  10.42ms   90.79%
    Req/Sec    45.41k   672.68    51.41k    76.31%
  Latency Distribution
     50%    1.09ms
     75%    1.12ms
     90%    1.16ms
     99%    1.91ms
  16267575 requests in 3.00m, 2.65GB read
Requests/sec:  90374.47
Transfer/sec:     15.08MB
```

``` text
taskset -c 0 ../build/cpvframework-tmp-release/CPVFrameworkTmp --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000
```

``` text
Running 3m test @ http://127.0.0.1:8000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   125.93ms    1.51ms 161.23ms   97.28%
    Req/Sec    39.88k   687.14    42.48k    97.11%
  Latency Distribution
     50%  125.93ms
     75%  126.46ms
     90%  126.88ms
     99%  127.57ms
  14268369 requests in 3.00m, 2.33GB read
Requests/sec:  79240.54
Transfer/sec:     13.22MB
```

``` text
taskset -c 0 ../build/cpvframework-tmp/CPVFrameworkTmp --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000
```

``` text
Running 3m test @ http://127.0.0.1:8000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   243.86ms   12.79ms 297.45ms   98.80%
    Req/Sec    41.13k    10.13k   78.12k    64.08%
  Latency Distribution
     50%  245.19ms
     75%  246.14ms
     90%  246.67ms
     99%  247.45ms
  13998283 requests in 3.00m, 2.28GB read
Requests/sec:  77728.01
Transfer/sec:     12.97MB
```

``` text
taskset -c 0,1 ../build/cpvframework-tmp-release/CPVFrameworkTmp --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000
```

``` text
Running 3m test @ http://127.0.0.1:8000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   530.42us  195.26us  12.75ms   80.52%
    Req/Sec    92.81k     1.03k   95.80k    83.28%
  Latency Distribution
     50%  449.00us
     75%  473.00us
     90%    0.88ms
     99%    0.94ms
  33246220 requests in 3.00m, 5.42GB read
Requests/sec: 184696.42
Transfer/sec:     30.82MB
```

``` text
taskset -c 0,1 ../build/cpvframework-tmp-release/CPVFrameworkTmp --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000
```

``` text
Running 3m test @ http://127.0.0.1:8000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    62.06ms    2.99ms 117.84ms   79.81%
    Req/Sec    71.58k     2.52k   81.52k    70.88%
  Latency Distribution
     50%   62.29ms
     75%   63.72ms
     90%   64.96ms
     99%   69.97ms
  25629260 requests in 3.00m, 4.18GB read
Requests/sec: 142340.35
Transfer/sec:     23.76MB
```

``` text
taskset -c 0,1 ../build/cpvframework-tmp/CPVFrameworkTmp --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000
```

``` text
Running 3m test @ http://127.0.0.1:8000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   135.54ms    9.31ms 208.30ms   72.40%
    Req/Sec    65.56k     3.54k   94.34k    70.28%
  Latency Distribution
     50%  136.24ms
     75%  141.78ms
     90%  146.26ms
     99%  152.97ms
  22303737 requests in 3.00m, 3.64GB read
Requests/sec: 123863.25
Transfer/sec:     20.67MB
```

# chart

https://codepen.io/plotly/pen/GJeKmY

``` javascript
var x = ['1 core 100 conn', '1 core 10K conn', '1 core 20K conn', '2 core 100 conn', '2 core 10K conn', '2 core 20K conn'];

var seastarResult = [98720.34, 80641.12, 75135.23, 187323.95, 138997.48, 121203.18];
var seastar = {
  x: x, 
  y: seastarResult,
  text: seastarResult,
  textposition: 'auto',
  name: 'seastar httpd 20191017', 
  type: 'bar'
};

var actixResult = [70044.36, 64791.17, 60714.15, 136587.49, 124748.53, 118195.03];
var actix = {
  x: x,
  y: actixResult,
  text: actixResult,
  textposition: 'auto',
  name: 'actix-web 1.0.8', 
  type: 'bar'
};

var aspnetResult = [39047.94, 31961.30, 28769.56, 74091.05, 61592.10, 57825.37];
var aspnet = {
  x: x,
  y: aspnetResult,
  text: aspnetResult,
  textposition: 'auto',
  name: 'Asp.NET Core 3.0.0', 
  type: 'bar'
};

var cpvResult = [90374.47, 79240.54, 77728.01, 184696.42, 142340.35, 123863.25];
var cpv = {
  x: x,
  y: cpvResult,
  text: cpvResult,
  textposition: 'auto',
  name: 'cpv-framework 0.1', 
  type: 'bar'
};

var data = [seastar, actix, aspnet, cpv];
var layout = {barmode: 'group'};

Plotly.newPlot('myDiv', data, layout);
```

Requests per second:

<img width="1138" alt="newplot" src="https://user-images.githubusercontent.com/16222094/67549682-ce70a580-f73f-11e9-98c9-37dec02c29c7.png">