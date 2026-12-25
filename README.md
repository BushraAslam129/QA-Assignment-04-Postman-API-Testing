# Assignment 04 | API testing with Postman and JMeter

Bushra Aslam · QA Internship

This project checks the JSONPlaceholder Posts API and measures response time, throughput and errors for a single-post request. JSONPlaceholder simulates writes, so the update and delete tests use an existing post independently.

## Run the functional tests

1. Download the repository ZIP and extract it. Open Postman and import the [collection](Postman/JSONPlaceholder_API_Testing.postman_collection.json).
2. Select **No Environment**. The recorded run used no environment file.
3. Open the collection, select **Run**, choose **Functional** and select all six requests.
4. Set **Iterations** to **1**, then select **Start run**. Review any failed assertions in the run results.

| Request | Expected HTTP status | What to check |
| --- | --- | --- |
| GET /posts | 200 | Array of 100 posts with id, userId, title and body |
| GET /posts/1 | 200 | One post with id 1 and the expected fields |
| POST /posts | 201 | Generated ID and submitted values |
| PUT /posts/1 | 200 | Unchanged ID and updated values |
| DELETE /posts/1 | 200 | Empty JSON object |
| GET /posts/9999 | 404 | Missing post returns an empty object |

The recorded Postman run passed **42 of 42 checks** with no failures or errors. The missing-post test passes when the API returns 404. The collection uses a response time target below 2,000 ms.

[Postman execution screenshot](Screenshots/Postman_Execution_Report.png)

## Run the JMeter test

Use Apache JMeter 5.6.3 and Java 21 with an internet connection. On Windows, launch JMeter from `bin/jmeter.bat`.

1. Select **File → Open** and choose the [test plan](JMeter/JSONPlaceholder_Load_Test.jmx).
2. Check that the Thread Group uses 10 users, a 5-second ramp-up and 5 loops per user.
3. Verify that the single HTTP Request sends GET to `http://jsonplaceholder.typicode.com/posts/1` with redirects enabled and that the Response Assertion checks for HTTP 200.
4. Save any previous results before selecting **Run → Clear All**. Select **Run → Start** once. Wait for all threads to finish.
5. In **View Results Tree**, inspect a sample's response code and JSON body. Check any failed samples for assertion or connection errors.
6. In **Summary Report**, review the **TOTAL** row. With one sampler, 10 users × 5 loops should produce 50 samples.

The JMeter sampler starts with HTTP and follows redirects. The Postman requests use HTTPS directly.

## JMeter results

The Summary Report recorded **50 successful requests out of 50**.

| Metric | Observed value |
| --- | ---: |
| Average response time | 55 ms |
| Minimum response time | 36 ms |
| Maximum response time | 372 ms |
| Standard deviation | 48.15 ms |
| Throughput | 10.6 requests/second |
| Error rate | 0.00% |

JMeter completed an average of 10.6 requests per second without recording a failure. The slowest request took about 6.8 times the average, but all 50 requests finished within the 2,000 ms target used in the Postman collection. This short run does not establish the API’s maximum capacity or long-term reliability.

[Summary Report](Screenshots/JMeter_Summary_Report.png) · [View Results Tree](Screenshots/JMeter_View_Results_Tree.png) · [Download CSV](JMeter/JMeter_Performance_Report.csv)
