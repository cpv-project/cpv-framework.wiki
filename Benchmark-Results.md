# 2019-08-28

benchmark environment:
4 core middle end vps, cpu model unknown
ubuntu 18.04.3, kernel 5.0.0-25-generic, somaxconn 65535

## seastar httpd

- git-version: a90afbe037fd96770569a65b2fbbae6532880193 (2019-08-20)
- reactor: epoll

taskset -c 0 ./a.out --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000

```
Running 3m test @ http://127.0.0.1:10000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.05ms  269.36us  14.19ms   91.52%
    Req/Sec    47.23k   726.58    52.30k    78.06%
  Latency Distribution
     50%    0.98ms
     75%    1.01ms
     90%    1.14ms
     99%    2.00ms
  16920595 requests in 3.00m, 2.08GB read
Requests/sec:  94002.24
Transfer/sec:     11.83MB
```

taskset -c 0 ./a.out --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000

```
Running 3m test @ http://127.0.0.1:10000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   127.85ms    2.10ms 148.94ms   97.21%
    Req/Sec    39.27k     1.47k   45.26k    74.47%
  Latency Distribution
     50%  127.92ms
     75%  128.37ms
     90%  128.96ms
     99%  130.09ms
  14050447 requests in 3.00m, 1.73GB read
Requests/sec:  78019.93
Transfer/sec:      9.82MB
```

taskset -c 0 ./a.out --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000

```
Running 3m test @ http://127.0.0.1:10000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   259.56ms    8.61ms 281.56ms   99.55%
    Req/Sec    38.65k    10.18k   73.18k    65.05%
  Latency Distribution
     50%  260.21ms
     75%  260.73ms
     90%  261.33ms
     99%  262.68ms
  13146748 requests in 3.00m, 1.62GB read
Requests/sec:  73031.98
Transfer/sec:      9.19MB
```

taskset -c 0,1 ./a.out --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000

```
Running 3m test @ http://127.0.0.1:10000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   522.47us  220.72us  16.36ms   94.51%
    Req/Sec    91.21k     1.24k   95.14k    81.36%
  Latency Distribution
     50%  598.00us
     75%  661.00us
     90%  691.00us
     99%  790.00us
  32670769 requests in 3.00m, 4.02GB read
Requests/sec: 181490.62
Transfer/sec:     22.85MB
```

taskset -c 0,1 ./a.out --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000

```
Running 3m test @ http://127.0.0.1:10000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    64.67ms    2.79ms 121.15ms   81.77%
    Req/Sec    68.88k     1.47k   74.95k    75.92%
  Latency Distribution
     50%   64.88ms
     75%   66.28ms
     90%   67.31ms
     99%   72.72ms
  24645668 requests in 3.00m, 3.03GB read
Requests/sec: 136865.72
Transfer/sec:     17.23MB
```

taskset -c 0,1 ./a.out --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:10000

```
Running 3m test @ http://127.0.0.1:10000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   141.38ms   12.63ms 245.96ms   76.92%
    Req/Sec    65.79k     3.58k   93.87k    71.51%
  Latency Distribution
     50%  144.43ms
     75%  151.39ms
     90%  153.17ms
     99%  155.94ms
  22385611 requests in 3.00m, 2.75GB read
Requests/sec: 124296.78
Transfer/sec:     15.65MB
```

## actix-web

- version: 1.0.5 (2019-07-18)
- reactor: epoll (mio and tokio doesn't support aio, and I didn't use tokio-linux-aio)
- logging and cookie middlewares are removed, and custom simple handler is added

```
fn hello_world() -> HttpResponse {
    HttpResponse::Ok()
        .content_type("text/plain")
        .body("Hello World!")
}
service(web::resource("/hello").route(web::get().to(hello_world)))
```

taskset -c 0 ./basics
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello

```
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.44ms   61.26us  12.12ms   73.74%
    Req/Sec    34.82k     0.95k   36.32k    75.42%
  Latency Distribution
     50%    1.43ms
     75%    1.48ms
     90%    1.52ms
     99%    1.57ms
  12474998 requests in 3.00m, 1.32GB read
Requests/sec:  69304.46
Transfer/sec:      7.53MB
```

taskset -c 0 ./basics
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello

```
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   152.00ms    5.70ms 434.30ms   95.44%
    Req/Sec    32.97k     1.57k   36.82k    75.28%
  Latency Distribution
     50%  151.73ms
     75%  152.64ms
     90%  153.96ms
     99%  161.48ms
  11801431 requests in 3.00m, 1.25GB read
Requests/sec:  65532.18
Transfer/sec:      7.12MB
```

taskset -c 0 ./basics
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello

```
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   313.25ms   11.18ms 557.72ms   96.55%
    Req/Sec    32.05k     4.63k   42.69k    67.31%
  Latency Distribution
     50%  311.56ms
     75%  316.90ms
     90%  320.38ms
     99%  335.11ms
  10911531 requests in 3.00m, 1.16GB read
Requests/sec:  60602.18
Transfer/sec:      6.59MB
```

taskset -c 0,1 ./basics
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello

```
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   699.19us  201.32us  17.63ms   99.53%
    Req/Sec    71.94k     1.18k   81.75k    97.53%
  Latency Distribution
     50%  692.00us
     75%  702.00us
     90%  713.00us
     99%  743.00us
  25774749 requests in 3.00m, 2.74GB read
Requests/sec: 143185.85
Transfer/sec:     15.57MB
```

taskset -c 0,1 ./basics
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello

```
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    75.00ms    2.39ms 145.28ms   92.77%
    Req/Sec    66.62k     2.97k   73.67k    71.97%
  Latency Distribution
     50%   75.17ms
     75%   75.63ms
     90%   76.02ms
     99%   82.31ms
  23833445 requests in 3.00m, 2.53GB read
Requests/sec: 132356.46
Transfer/sec:     14.39MB
```

taskset -c 0,1 ./basics
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8080/hello

```
Running 3m test @ http://127.0.0.1:8080/hello
  2 threads and 20000 connections
    Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   146.25ms    5.31ms 194.29ms   89.12%
    Req/Sec    63.25k     2.95k   92.86k    71.60%
  Latency Distribution
     50%  145.89ms
     75%  148.81ms
     90%  150.42ms
     99%  163.01ms
  21464430 requests in 3.00m, 2.28GB read
Requests/sec: 119237.15
Transfer/sec:     12.96MB
```

# Asp.NET Core

- version: 3.0 preview 8 (2018-08-15)
- reactor: epoll
- build: dotnet build -c Release
- update appsettings.json: set Logging.LogLevel.Default to Warning
- before execute: export ASPNETCORE_ENVIRONMENT=Production

taskset -c 0 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000

```
Running 3m test @ http://127.0.0.1:5000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     2.71ms    1.20ms  56.51ms   92.71%
    Req/Sec    18.76k     2.01k   20.38k    92.14%
  Latency Distribution
     50%    2.52ms
     75%    2.58ms
     90%    3.30ms
     99%    5.10ms
  6720662 requests in 3.00m, 788.35MB read
Requests/sec:  37330.98
Transfer/sec:      4.38MB
```

taskset -c 0 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000

```
Running 3m test @ http://127.0.0.1:5000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   347.30ms  165.20ms   7.31s    98.16%
    Req/Sec    14.96k     9.27k   42.36k    66.50%
  Latency Distribution
     50%  339.30ms
     75%  374.97ms
     90%  400.27ms
     99%  440.28ms
  5235376 requests in 3.00m, 614.12MB read
Requests/sec:  29083.50
Transfer/sec:      3.41MB
```

taskset -c 0 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 30000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000

```
Running 3m test @ http://127.0.0.1:5000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   719.20ms  414.39ms  27.50s    99.35%
    Req/Sec    18.07k    18.38k   76.61k    82.85%
  Latency Distribution
     50%  719.28ms
     75%  755.16ms
     90%  785.41ms
     99%  926.96ms
  4859975 requests in 3.00m, 570.08MB read
Requests/sec:  26986.83
Transfer/sec:      3.17MB
```

taskset -c 0,1 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000

```
Running 3m test @ http://127.0.0.1:5000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.61ms    1.80ms  80.98ms   96.04%
    Req/Sec    36.59k     2.09k   52.09k    95.69%
  Latency Distribution
     50%    1.33ms
     75%    1.43ms
     90%    1.59ms
     99%   10.98ms
  13107697 requests in 3.00m, 1.50GB read
Requests/sec:  72811.97
Transfer/sec:      8.54MB
```

taskset -c 0,1 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000

```
Running 3m test @ http://127.0.0.1:5000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   164.64ms   54.26ms   3.50s    95.63%
    Req/Sec    30.49k     9.42k   53.21k    67.26%
  Latency Distribution
     50%  159.71ms
     75%  182.26ms
     90%  200.73ms
     99%  232.79ms
  10908726 requests in 3.00m, 1.25GB read
Requests/sec:  60572.02
Transfer/sec:      7.11MB
```

taskset -c 0,1 dotnet ./bin/Release/netcoreapp3.0/dotnet-web.dll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:5000

```
Running 3m test @ http://127.0.0.1:5000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   341.24ms  152.11ms   7.14s    98.74%
    Req/Sec    30.15k    15.64k   70.67k    64.35%
  Latency Distribution
     50%  329.01ms
     75%  371.28ms
     90%  416.42ms
     99%  496.94ms
  10120349 requests in 3.00m, 1.16GB read
Requests/sec:  56215.63
Transfer/sec:      6.59MB
```

## cpv-framework

- git version: 360d252e3cbabd04f231a20d6128b09e7c78919d (2019-08-28)
- reactor: epoll

taskset -c 0 ../build/cpvframework-tmp/CPVFrameworkTmp --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000

```
Running 3m test @ http://127.0.0.1:8000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency     1.12ms  171.57us  10.69ms   91.89%
    Req/Sec    44.69k   647.23    55.72k    82.44%
  Latency Distribution
     50%    1.10ms
     75%    1.13ms
     90%    1.17ms
     99%    2.00ms
  16011316 requests in 3.00m, 2.61GB read
Requests/sec:  88945.54
Transfer/sec:     14.84MB
```

taskset -c 0 ../build/cpvframework-tmp/CPVFrameworkTmp --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000

```
Running 3m test @ http://127.0.0.1:8000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   130.51ms    1.44ms 189.26ms   86.94%
    Req/Sec    38.48k     0.95k   41.07k    92.83%
  Latency Distribution
     50%  130.63ms
     75%  131.20ms
     90%  131.65ms
     99%  132.37ms
  13767876 requests in 3.00m, 2.24GB read
Requests/sec:  76464.58
Transfer/sec:     12.76MB
```

taskset -c 0 ../build/cpvframework-tmp/CPVFrameworkTmp --task-quota-ms=20 --smp=1 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000

```
Running 3m test @ http://127.0.0.1:8000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   253.60ms   10.05ms 279.59ms   99.33%
    Req/Sec    39.57k     7.92k   76.80k    69.48%
  Latency Distribution
     50%  254.49ms
     75%  255.51ms
     90%  256.26ms
     99%  257.41ms
  13465908 requests in 3.00m, 2.19GB read
Requests/sec:  74793.67
Transfer/sec:     12.48MB
```

taskset -c 0,1 ../build/cpvframework-tmp/CPVFrameworkTmp --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 100 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000

```
Running 3m test @ http://127.0.0.1:8000
  2 threads and 100 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   559.41us  201.81us  12.68ms   82.30%
    Req/Sec    88.27k     0.89k   90.50k    81.36%
  Latency Distribution
     50%  480.00us
     75%  502.00us
     90%    0.94ms
     99%    1.00ms
  31620224 requests in 3.00m, 5.15GB read
Requests/sec: 175665.87
Transfer/sec:     29.32MB
```

taskset -c 0,1 ../build/cpvframework-tmp/CPVFrameworkTmp --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 10000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000

```
Running 3m test @ http://127.0.0.1:8000
  2 threads and 10000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency    63.81ms    3.76ms 125.79ms   70.06%
    Req/Sec    69.39k     1.20k   76.75k    86.50%
  Latency Distribution
     50%   64.96ms
     75%   66.41ms
     90%   67.43ms
     99%   68.90ms
  24830031 requests in 3.00m, 4.05GB read
Requests/sec: 137893.25
Transfer/sec:     23.01MB
```

taskset -c 0,1 ../build/cpvframework-tmp/CPVFrameworkTmp --task-quota-ms=20 --smp=2 --reactor-backend=epoll
taskset -c 2,3 ./wrk -c 20000 -t 2 -d 180s --latency --timeout 100s http://127.0.0.1:8000

```
Running 3m test @ http://127.0.0.1:8000
  2 threads and 20000 connections
  Thread Stats   Avg      Stdev     Max   +/- Stdev
    Latency   138.20ms    9.79ms 237.93ms   73.13%
    Req/Sec    64.94k     2.68k   92.20k    75.27%
  Latency Distribution
     50%  140.28ms
     75%  144.98ms
     90%  147.83ms
     99%  152.26ms
  22084957 requests in 3.00m, 3.60GB read
Requests/sec: 122610.02
Transfer/sec:     20.46MB
```

# chart

https://codepen.io/plotly/pen/GJeKmY

``` javascript
var x = ['1 core 100 conn', '1 core 10K conn', '1 core 20K conn', '2 core 100 conn', '2 core 10K conn', '2 core 20K conn'];

var seastarResult = [94002.24, 78019.93, 73031.98, 181490.62, 136865.72, 124296.78];
var seastar = {
  x: x, 
  y: seastarResult,
  text: seastarResult,
  textposition: 'auto',
  name: 'seastar httpd', 
  type: 'bar'
};

var actixResult = [69304.46, 65532.18, 60602.18, 143185.85, 132356.46, 119237.15];
var actix = {
  x: x,
  y: actixResult,
  text: actixResult,
  textposition: 'auto',
  name: 'actix-web', 
  type: 'bar'
};

var aspnetResult = [37330.98, 29083.50, 26986.83, 72811.97, 60572.02, 56215.63];
var aspnet = {
  x: x,
  y: aspnetResult,
  text: aspnetResult,
  textposition: 'auto',
  name: 'Asp.NET Core', 
  type: 'bar'
};

var cpvResult = [88945.54, 76464.58, 74793.67, 175665.87, 137893.25, 122610.02];
var cpv = {
  x: x, 
  y: cpvResult,
  text: cpvResult,
  textposition: 'auto',
  name: 'cpv-framework', 
  type: 'bar'
};

var data = [seastar, actix, aspnet, cpv];
var layout = {barmode: 'group'};

Plotly.newPlot('myDiv', data, layout);
```

Requests per second:

<img width="1405" alt="screenshot" src="https://user-images.githubusercontent.com/16222094/63829428-766a2c80-c9a4-11e9-9ddc-61b611a54003.png">