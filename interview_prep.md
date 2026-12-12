## **Answers to five technical questions**
1. Explain a LEFT JOIN
   A LEFT JOIN returns all rows from the left table and the matched rows from the right table. Where there's no match, the result contains NULLs for the right table's columns.
2. How you handle missing data
   Understand why it's missing
   Quantify it — calculate the percentage and pattern of missingness per column.
   Choose a treatment:
   Drop rows/columns only if missingness is small (<5%) and random.
   Impute — mean/median for numeric, mode for categorical; or better, model-based imputation (e.g., KNN, regression, multiple imputation) when the data warrants it.
   Flag missingness with an indicator variable when the fact of being missing is itself informative.
   Document and validate — record every decision and check that imputation didn't distort distributions or bias results.
3. Mean versus median
    Mean is the average of a set of numbers, calculated by adding all the numbers together and dividing by how many numbers are in the set.
   Median is the middle value when data is ordered. It's robust to outliers and skew.
4. What a p-value means
   A p-value is the probability of observing data at least as extreme as what you observed, assuming the null hypothesis is true. It is not the probability that the null hypothesis is true, nor a measure of effect size.
5.How you would investigate a sudden drop in sales
   Validate the data first. Check for tracking/ETL breakage, missing days, duplicate rows, or a definition change. Many "drops" are measurement artefacts.
   Characterise the drop. When did it start? Is it a step change or gradual? How large relative to normal variance (compare to historical ranges, seasonality)?
   Segment the data. Break sales down by product, region, channel, customer segment, and cohort to localise where the drop is concentrated.
   Form and test hypotheses:
   Internal: pricing changes, stock-outs, site/app bugs, campaign end, checkout failures.
   External: competitor launch, seasonality, market/economic shift, weather, regulation.
   Customer behaviour: traffic vs. conversion decomposition — is it fewer visitors or lower conversion rate?
   Quantify impact and recommend action. Size the revenue effect, confirm the root cause with evidence, and propose a fix plus a monitoring alert to catch recurrence.
  
  
## **Two behavioural questions using the STAR method (Situation, Task, Action, Result).**
1. Tell me about a time you used data to solve a problem.
   Situation: Data tabulated from a conference on how it went and the reviews made by the attendees.
   Task: Assigned as a data analyst to record the reviews made by the attendees and analyze accordingly while giving a way forward.
   Action: As a data analyst I prepared a google form for the attendees and used it to get their reviews on the conference. Later on I analyzed the data and their complains and also what went well and gave feedback on the way forward plus suggestions for a better conference.
   Result: After consideration from the event organizers on the feedback and suggestions given to the they managed to adopt them and a consecutive event produced better results

2. Tell me about a time you had to explain a technical result to a non-technical audience.
   Situation: I was assigned an audience to explain them a technical result of work that had been done and they were to use this for a certain event in three weeks time.
   Task: As the 'teacher' in this certain situation I was to explain the results to my audience.
   Action: Step by step I took my audience through everything and on our final session I arranged a Q&A to address their concerns
   Result: Based on the information gained from me the audience was able to attend their event and performed well others even getting awards for their exemplary performance. They ended up enjoying the event and look forward to similar in the near future.
