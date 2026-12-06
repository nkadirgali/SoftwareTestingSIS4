# SIS 4 — Simple Performance Test

## 1. Target Application

The target application is a small HTTP server designed for performance testing practice.


The server configuration is:

- WORKERS = 5
- WORK_SECONDS = 0.05 seconds

Each request requires approximately 50 milliseconds of processing time.

The theoretical server capacity is:

$$
C=\frac{5}{0.05}=100\text{ requests/second}
$$

This value represents the theoretical maximum under ideal conditions.

## 2. Performance Requirement

The performance requirement is defined as follows:

With **50 concurrent users** performing item listing and item detail operations, the p95 response time must remain below 200 ms, the p99 response time must remain below 500 ms, and the error rate must remain below 1%, sustained for 60 seconds, on a local Windows environment running Python and Locust, with the configured dataset.

The requirement will be evaluated using the results obtained from the load test.

## 3. Prediction Before Testing

The prediction was made before executing the load test.

### 3.1. Server Capacity

The server can process five requests simultaneously. Each request takes 0.05 seconds.

$$
C=\frac{WORKERS}{WORK\_SECONDS}
$$

$$
C=\frac{5}{0.05}=100\text{ req/s}
$$

The theoretical server capacity is 100 requests per second.

### 3.2. Requests per Second per Virtual User

Using Little's Law:

$$
L=\lambda\times W
$$

For one virtual user, the average cycle time is:

$$
W=1.0+0.05=1.05\text{ seconds}
$$

Therefore:

$$
\lambda=\frac{1}{1.05}\approx0.95\text{ req/s}
$$

One virtual user is expected to generate approximately 0.95 requests per second under low-load conditions.

### 3.3. Predicted Saturation Point

The estimated number of users required to reach the theoretical server capacity is:

$$
N=\frac{100}{0.95}\approx105
$$

The predicted saturation point is approximately 105 concurrent users.

### 3.4. Prediction Summary

| Metric | Predicted value |
|---|---:|
| Server capacity | 100 req/s |
| Requests per second per user | 0.95 req/s |
| Users at the knee | 105 |
| Expected low-load response time | Approximately 50 ms |

These values are theoretical predictions. The actual results may differ due to HTTP overhead, thread scheduling, and resource competition between the server and the load generator.

## 4. Test Execution

The application was started locally, and Locust was used to generate concurrent HTTP requests.

The test was planned at four load levels:

| Test | Concurrent users | Spawn rate | Duration |
|---|---:|---:|---:|
| 1 | 20 | 5 users/s | 60 seconds |
| 2 | 50 | 10 users/s | 60 seconds |
| 3 | 100 | 20 users/s | 60 seconds |
| 4 | 150 | 25 users/s | 60 seconds |

Each load level was tested separately.

The following metrics were collected:

- Throughput (requests per second).
- Median response time (p50).
- 95th percentile response time (p95).
- 99th percentile response time (p99).
- Error rate.

The test results were exported to CSV files for further analysis.

## 5. Test Results

The following table will contain the actual measurements obtained from Locust.

| Users | Throughput (req/s) | p50 (ms) | p95 (ms) | p99 (ms) | Error rate |
|---:|---:|---:|---:|---:|---:|
| 20 | 18.07 | 53 | 64 | 160 | 0 |
| 50 | 45.72 | 53 | 74 | 150 | 0 |
| 100 | 88.57 | 83 | 180 | 270 | 0 |
| 150 | 94.02 | 550 | 640 | 700 | 0 |
| 200 | 86.22 | 1100 | 2100 | 2300 | 0 |

The results will be used to identify the relationship between the number of concurrent users, throughput, and response time.

## 6. Analysis

### 6.1. Saturation Point

The theoretical server capacity was predicted to be 100 requests per second, with an estimated saturation point of approximately 105 concurrent users.

The measured throughput was 88.57 requests per second at 100 users and 94.02 requests per second at 150 users.

At 200 users, throughput decreased to 86.22 requests per second, while response times increased significantly.

The results suggest that the system begins to experience saturation-related performance degradation between 100 and 150 concurrent users.

The maximum measured throughput was 94.02 requests per second, which is approximately 94.02% of the theoretical server capacity.

However, this throughput was achieved with a p95 response time of 640 ms, indicating that the system was already experiencing significant latency.

### 6.2. Comparison with Prediction

The predicted saturation point was approximately 105 concurrent users.

The measured results indicate that the system begins to experience significant performance degradation between 100 and 150 concurrent users.

Therefore, the prediction was reasonably close to the observed saturation region.

The theoretical capacity was 100 requests per second, while the maximum measured throughput was 94.02 requests per second.

The difference may be explained by HTTP processing overhead, thread scheduling, and competition for system resources between the application and the load generator.

## 7. Conclusion

This assignment evaluated the performance of a locally hosted HTTP application using Locust.

The theoretical server capacity was calculated as 100 requests per second. Based on Little's Law, the predicted saturation point was approximately 105 concurrent users.

The maximum measured throughput was 94.02 requests per second at 150 concurrent users.

The results suggest that the application begins to experience significant performance degradation between 100 and 150 concurrent users.

At 200 concurrent users, throughput decreased to 86.22 requests per second, while the p95 response time increased to 2100 ms.

The error rate remained at 0% across all tested load levels.

The performance requirement for 50 concurrent users was satisfied, with a p95 response time of 74 ms, a p99 response time of 150 ms, and an error rate of 0%.