1. Get total learners and learner with 2 completed chapters `/api/v1/dashboard/learners`
```json
{
   // total learners
   "total": 4
   "quarterly": [
       {
          "count": "7",
          "quarter": "2017.Q4"
       }
    ]
}
```
2. Get chapters with more than 2 completion status `/api/v1/dashboard/completed`
3. Number of content creators and content creators with more than 10 chapters created `/api/v1/dashboard/creators`