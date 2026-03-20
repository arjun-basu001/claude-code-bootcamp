# 🐛 Debugging Templates: Strategies for Debugging with Claude Code

**Master the art of debugging with AI assistance**

---

## 📋 Table of Contents

1. [Debugging Principles](#debugging-principles)
2. [Error Analysis Prompts](#error-analysis-prompts)
3. [Backend Debugging](#backend-debugging)
4. [Frontend Debugging](#frontend-debugging)
5. [Database Debugging](#database-debugging)
6. [Performance Debugging](#performance-debugging)
7. [Integration Debugging](#integration-debugging)
8. [Production Debugging](#production-debugging)
9. [Debugging Workflows](#debugging-workflows)
10. [Prevention Strategies](#prevention-strategies)

---

## 🎯 Debugging Principles

### The Scientific Method for Debugging

1. **Observe**: What is the actual behavior?
2. **Hypothesize**: What might be causing it?
3. **Test**: How can we verify the hypothesis?
4. **Analyze**: What do the results tell us?
5. **Fix**: Implement the solution
6. **Verify**: Confirm the fix works

### Effective Debugging with Claude

**DO:**
- ✅ Provide complete error messages
- ✅ Include relevant code context
- ✅ Describe expected vs actual behavior
- ✅ Share what you've already tried
- ✅ Include environment details
- ✅ Provide minimal reproducible examples

**DON'T:**
- ❌ Just say "it doesn't work"
- ❌ Omit error messages
- ❌ Provide code without context
- ❌ Skip describing expected behavior
- ❌ Forget to mention recent changes

---

## 🔍 Error Analysis Prompts

### 1. General Error Analysis

```
I'm getting this error in my [project type] application:

Error Message:
[Paste complete error message with stack trace]

Context:
- What I was trying to do: [description]
- Expected behavior: [description]
- Actual behavior: [description]
- When it occurs: [always/sometimes/specific conditions]

Relevant Code:
[Paste code where error occurs]

Environment:
- Language/Framework: [e.g., Node.js 18, React 18]
- Database: [if relevant]
- OS: [if relevant]

What I've tried:
1. [Attempt 1]
2. [Attempt 2]

Please:
1. Explain what's causing this error
2. Provide a fix with explanation
3. Suggest how to prevent similar errors
4. Recommend debugging tools or techniques
```

### 2. Intermittent Error

```
I have an intermittent error that's hard to reproduce:

Error: [error message]

Occurrence Pattern:
- Happens: [frequency, e.g., 1 in 10 requests]
- Conditions: [when it seems to occur]
- Cannot reproduce: [when trying to debug]

Code:
[Relevant code]

Possible factors:
- Concurrent requests
- Race conditions
- External API timeouts
- [Other factors]

Help me:
1. Identify potential causes
2. Add logging to capture more information
3. Implement error handling
4. Create a reproducible test case
5. Suggest monitoring strategies
```

### 3. Silent Failure

```
My code isn't throwing errors, but it's not working correctly:

Expected Behavior:
[What should happen]

Actual Behavior:
[What actually happens]

Code:
[Relevant code]

Debugging Information:
- Console logs: [what you see]
- Database state: [if checked]
- API responses: [if applicable]

No errors in:
- Console
- Server logs
- Network tab

Help me:
1. Identify where the logic is failing
2. Add appropriate debugging statements
3. Find the root cause
4. Implement proper error handling
5. Add validation to catch this earlier
```

---

## 🔧 Backend Debugging

### 1. API Endpoint Not Working

```
My API endpoint isn't working as expected:

Endpoint: [METHOD] /api/path

Request:
```json
{
  "field": "value"
}
```

Expected Response: [status code and body]
Actual Response: [status code and body]

Error Message (if any):
[Error message]

Endpoint Code:
[Controller and route code]

Middleware:
[Authentication, validation, etc.]

What I've checked:
- [ ] Route is registered
- [ ] Middleware is applied correctly
- [ ] Request reaches the controller
- [ ] Database query executes
- [ ] Response is sent

Help me:
1. Identify where the request is failing
2. Add debugging logs at each step
3. Fix the issue
4. Add proper error handling
5. Write tests to prevent regression
```

### 2. Database Query Issues

```
My database query isn't returning expected results:

Query:
[Paste query code - Prisma, SQL, etc.]

Expected Result:
[What you expect]

Actual Result:
[What you get]

Database State:
[Relevant table data or schema]

ORM/Query Builder: [Prisma, TypeORM, raw SQL, etc.]

Issue:
- [ ] Returns no results
- [ ] Returns wrong results
- [ ] Returns too many results
- [ ] Performance is slow
- [ ] Throws an error: [error message]

Help me:
1. Identify the query issue
2. Fix the query
3. Optimize if needed
4. Add proper error handling
5. Suggest indexes if performance is an issue
```

### 3. Authentication/Authorization Bug

```
Users are experiencing authentication/authorization issues:

Problem:
- [ ] Cannot log in
- [ ] Token not working
- [ ] Unauthorized access
- [ ] Session expires too quickly
- [ ] Other: [description]

Authentication Code:
[Login, token generation, middleware]

Error Message:
[If any]

Token Details:
- Type: [JWT, session, etc.]
- Storage: [cookie, localStorage, etc.]
- Expiration: [time]

What happens:
1. User logs in: [success/failure]
2. Token is generated: [yes/no]
3. Token is sent to client: [yes/no]
4. Client stores token: [yes/no]
5. Client sends token in requests: [yes/no]
6. Server validates token: [success/failure]

Help me:
1. Identify where the auth flow breaks
2. Fix the issue
3. Add proper error messages
4. Implement security best practices
5. Add logging for debugging
```

### 4. Memory Leak

```
My Node.js application has a memory leak:

Symptoms:
- Memory usage increases over time
- Application slows down
- Eventually crashes with: [error]

Memory Profile:
[Heap snapshot data if available]

Suspected Code:
[Code that might be causing the leak]

Patterns:
- Event listeners
- Timers/intervals
- Cached data
- Database connections
- [Other patterns]

Help me:
1. Identify the source of the leak
2. Fix the leak
3. Add proper cleanup
4. Implement monitoring
5. Suggest tools for memory profiling
```

---

## ⚛️ Frontend Debugging

### 1. React Component Not Rendering

```
My React component isn't rendering correctly:

Component:
[Paste component code]

Expected:
[What should render]

Actual:
- [ ] Nothing renders
- [ ] Wrong content renders
- [ ] Renders but looks wrong
- [ ] Renders then disappears

Console Errors:
[Any errors]

Console Warnings:
[Any warnings]

Props Received:
[Log of props]

State:
[Log of state]

Help me:
1. Identify why it's not rendering
2. Fix the issue
3. Add proper error boundaries
4. Implement better debugging
5. Add PropTypes or TypeScript types
```

### 2. State Not Updating

```
My React state isn't updating as expected:

Component:
[Component code with state management]

State Management: [useState, Redux, Context, etc.]

Issue:
- [ ] setState doesn't trigger re-render
- [ ] State updates but UI doesn't
- [ ] State updates with wrong value
- [ ] State updates are delayed

Code:
[State update code]

Console Logs:
- Before update: [value]
- After update: [value]
- In render: [value]

Help me:
1. Identify why state isn't updating
2. Fix the state update logic
3. Ensure proper re-rendering
4. Add debugging for state changes
5. Implement best practices
```

### 3. Infinite Re-render Loop

```
My React component is stuck in an infinite re-render loop:

Error:
"Too many re-renders. React limits the number of renders to prevent an infinite loop."

Component:
[Component code]

Suspected Causes:
- [ ] setState in render
- [ ] useEffect without dependencies
- [ ] Props changing on every render
- [ ] Context value changing

Code:
[Relevant code]

Help me:
1. Identify what's causing the loop
2. Fix the issue
3. Add proper dependency arrays
4. Implement memoization if needed
5. Prevent similar issues
```

### 4. API Call Issues

```
My frontend API calls aren't working:

API Call Code:
[Fetch/axios code]

Issue:
- [ ] Request doesn't send
- [ ] Gets CORS error
- [ ] Returns 401/403
- [ ] Returns wrong data
- [ ] Times out

Network Tab:
- Request URL: [URL]
- Request Method: [method]
- Status Code: [code]
- Request Headers: [headers]
- Response: [response]

Error Message:
[If any]

Backend:
- Endpoint works in Postman: [yes/no]
- CORS configured: [yes/no]
- Authentication required: [yes/no]

Help me:
1. Identify the issue
2. Fix the API call
3. Add proper error handling
4. Implement loading states
5. Add retry logic if needed
```

---

## 🗄️ Database Debugging

### 1. Migration Failure

```
My database migration is failing:

Migration Tool: [Prisma, TypeORM, raw SQL, etc.]

Error Message:
[Complete error message]

Migration Code:
[Migration file]

Current Schema:
[Relevant parts of current schema]

Target Schema:
[What you're trying to achieve]

Database: [PostgreSQL, MySQL, etc.]

Help me:
1. Understand why the migration is failing
2. Fix the migration
3. Handle existing data
4. Create a rollback plan
5. Test the migration safely
```

### 2. Data Integrity Issue

```
I have data integrity issues in my database:

Problem:
- [ ] Orphaned records
- [ ] Duplicate data
- [ ] Inconsistent relationships
- [ ] Constraint violations
- [ ] Other: [description]

Affected Tables:
[Table names and relationships]

Example Bad Data:
[Sample of problematic data]

How It Happened:
[If known]

Schema:
[Relevant schema]

Help me:
1. Identify the root cause
2. Clean up existing bad data
3. Prevent future occurrences
4. Add proper constraints
5. Write a data validation script
```

### 3. Slow Query

```
This database query is too slow:

Query:
[Query code]

Execution Time: [time]
Target Time: [desired time]

Table Sizes:
- Table 1: [row count]
- Table 2: [row count]

EXPLAIN Output:
[Query execution plan]

Indexes:
[Current indexes on involved tables]

Database: [PostgreSQL, MySQL, etc.]

Help me:
1. Identify performance bottlenecks
2. Optimize the query
3. Suggest appropriate indexes
4. Rewrite if necessary
5. Implement query caching if appropriate
```

---

## ⚡ Performance Debugging

### 1. Slow API Response

```
My API endpoint is responding slowly:

Endpoint: [METHOD] /api/path
Response Time: [current time]
Target Time: [desired time]

Endpoint Code:
[Code]

Profiling Data:
[If available]

Suspected Bottlenecks:
- [ ] Database queries
- [ ] External API calls
- [ ] Large data processing
- [ ] N+1 query problem
- [ ] Lack of caching

Help me:
1. Identify the bottleneck
2. Optimize the slow parts
3. Implement caching
4. Add database indexes
5. Suggest monitoring tools
```

### 2. High Memory Usage

```
My application is using too much memory:

Current Usage: [memory amount]
Expected Usage: [memory amount]

Application: [Node.js, React, etc.]

Memory Profile:
[Heap snapshot or profiling data]

Suspected Issues:
- [ ] Large data structures
- [ ] Memory leaks
- [ ] Inefficient algorithms
- [ ] Too much caching

Relevant Code:
[Code that might be causing high memory usage]

Help me:
1. Identify memory-intensive operations
2. Optimize memory usage
3. Fix any leaks
4. Implement streaming for large data
5. Add memory monitoring
```

### 3. Slow Page Load

```
My web page loads too slowly:

Current Load Time: [time]
Target Load Time: [time]

Lighthouse Score:
[If available]

Network Waterfall:
[Description or screenshot]

Issues:
- [ ] Large bundle size
- [ ] Too many requests
- [ ] Unoptimized images
- [ ] Blocking resources
- [ ] Slow API calls

Tech Stack: [React, Vue, etc.]

Help me:
1. Identify performance bottlenecks
2. Optimize bundle size
3. Implement code splitting
4. Optimize images
5. Add lazy loading
6. Implement caching strategies
```

---

## 🔗 Integration Debugging

### 1. Third-Party API Issues

```
I'm having issues integrating with a third-party API:

API: [API name]
Endpoint: [endpoint]

Issue:
- [ ] Authentication fails
- [ ] Request times out
- [ ] Returns unexpected response
- [ ] Rate limited
- [ ] Other: [description]

My Code:
[Integration code]

API Documentation:
[Link or relevant excerpts]

Request:
[What I'm sending]

Response:
[What I'm getting]

Error:
[Error message]

Help me:
1. Identify the integration issue
2. Fix the request
3. Add proper error handling
4. Implement retry logic
5. Add request/response logging
```

### 2. CORS Issues

```
I'm getting CORS errors:

Error Message:
[Complete CORS error]

Frontend:
- URL: [frontend URL]
- Making request to: [backend URL]

Backend CORS Configuration:
[CORS middleware code]

Request Headers:
[Headers being sent]

Browser: [Chrome, Firefox, etc.]

What I've tried:
[Previous attempts]

Help me:
1. Understand the CORS issue
2. Configure CORS correctly
3. Handle preflight requests
4. Set appropriate headers
5. Test the fix
```

---

## 🚀 Production Debugging

### 1. Production-Only Bug

```
This bug only occurs in production, not in development:

Bug Description:
[What's happening]

Production Environment:
- Hosting: [platform]
- Node version: [version]
- Environment variables: [relevant ones]

Development Environment:
- Same code works fine
- Differences: [any known differences]

Error Logs:
[Production error logs]

Code:
[Relevant code]

Help me:
1. Identify environment-specific issues
2. Reproduce locally
3. Fix the bug
4. Add environment-specific logging
5. Prevent similar issues
```

### 2. Analyzing Error Logs

```
I need help analyzing production error logs:

Error Frequency: [how often]

Log Entries:
[Paste relevant log entries]

Patterns Noticed:
[Any patterns you see]

Affected Users:
- All users or specific ones?
- Specific browsers/devices?
- Specific features?

Recent Changes:
[Recent deployments or changes]

Help me:
1. Identify the root cause
2. Understand the error pattern
3. Prioritize fixes
4. Implement better logging
5. Set up alerts
```

---

## 🔄 Debugging Workflows

### Systematic Debugging Process

```
I need a systematic approach to debug this complex issue:

Problem:
[High-level description]

System:
[Architecture overview]

Symptoms:
1. [Symptom 1]
2. [Symptom 2]

What I know:
- [Known fact 1]
- [Known fact 2]

What I don't know:
- [Unknown 1]
- [Unknown 2]

Help me create a debugging plan:
1. What information should I gather first?
2. What tools should I use?
3. What hypotheses should I test?
4. In what order should I investigate?
5. How can I isolate the issue?
6. What logging should I add?
```

### Root Cause Analysis

```
I fixed a bug but want to understand the root cause:

Bug:
[Description]

Symptoms:
[What users experienced]

Immediate Cause:
[What was wrong in the code]

Fix Applied:
[What I changed]

Help me perform root cause analysis:
1. Why did this bug exist?
2. Why wasn't it caught earlier?
3. What process failed?
4. How can we prevent similar bugs?
5. What tests should we add?
6. What code reviews should we improve?
7. What documentation should we update?
```

---

## 🛡️ Prevention Strategies

### 1. Adding Defensive Code

```
Help me add defensive programming to prevent bugs:

Code:
[Current code]

Potential Issues:
- [ ] Null/undefined values
- [ ] Invalid input
- [ ] Network failures
- [ ] Race conditions
- [ ] Edge cases

Add:
1. Input validation
2. Error handling
3. Type checking
4. Boundary checks
5. Logging
6. Graceful degradation

Provide:
- Defensive version of the code
- Explanation of protections added
- Test cases for edge cases
```

### 2. Improving Error Messages

```
My error messages aren't helpful for debugging:

Current Error Messages:
[Examples of current errors]

Code:
[Error handling code]

Improve error messages to include:
1. What went wrong
2. Why it went wrong
3. What was expected
4. How to fix it
5. Relevant context (IDs, values)

Provide:
- Improved error handling code
- Error message templates
- Logging strategy
- User-friendly vs developer error messages
```

### 3. Adding Observability

```
Add observability to make debugging easier:

Application:
[Description]

Current Logging:
[What's currently logged]

Add:
1. Structured logging
2. Request tracing
3. Performance metrics
4. Error tracking
5. Health checks

Tools Available:
[Logging service, APM, etc.]

Provide:
1. Logging strategy
2. What to log at each level
3. Correlation IDs implementation
4. Metrics to track
5. Alert conditions
```

---

## 🧰 Debugging Tools & Techniques

### Backend Debugging Tools

```
Recommend debugging tools for my backend:

Stack: [Node.js, Python, etc.]
Framework: [Express, FastAPI, etc.]

Needs:
- [ ] Request logging
- [ ] Performance profiling
- [ ] Memory profiling
- [ ] Database query analysis
- [ ] Error tracking

Provide:
1. Recommended tools
2. Setup instructions
3. Usage examples
4. Integration with existing code
5. Best practices
```

### Frontend Debugging Tools

```
Recommend debugging tools for my frontend:

Stack: [React, Vue, etc.]

Needs:
- [ ] Component debugging
- [ ] State inspection
- [ ] Performance profiling
- [ ] Network debugging
- [ ] Error tracking

Provide:
1. Browser DevTools techniques
2. React DevTools usage
3. Performance profiling
4. Network analysis
5. Error tracking setup (Sentry, etc.)
```

---

## 📝 Debugging Checklist

### Before Asking for Help

- [ ] Read the complete error message
- [ ] Check the stack trace
- [ ] Verify recent code changes
- [ ] Check environment variables
- [ ] Review relevant documentation
- [ ] Search for similar issues
- [ ] Try to reproduce consistently
- [ ] Isolate the problem
- [ ] Check logs
- [ ] Verify dependencies are up to date

### Information to Provide

- [ ] Complete error message
- [ ] Stack trace
- [ ] Relevant code
- [ ] Expected vs actual behavior
- [ ] Steps to reproduce
- [ ] Environment details
- [ ] What you've already tried
- [ ] Recent changes

---

## 💡 Debugging Tips

### General Tips

1. **Rubber Duck Debugging**: Explain the problem out loud (or to Claude)
2. **Binary Search**: Comment out half the code to isolate the issue
3. **Add Logging**: Strategic console.logs or debug statements
4. **Check Assumptions**: Verify what you think is true
5. **Take Breaks**: Fresh eyes often spot issues faster
6. **Read Error Messages Carefully**: They usually tell you what's wrong
7. **Use Debugger**: Step through code line by line
8. **Simplify**: Create minimal reproducible example

### Claude-Specific Tips

1. **Provide Context**: More context = better help
2. **Be Specific**: "Doesn't work" is not helpful
3. **Show Attempts**: Share what you've tried
4. **Ask for Explanations**: Understand the fix, don't just apply it
5. **Iterate**: Follow up with more details if needed
6. **Request Tests**: Ask for tests to prevent regression

---

**Remember:** Debugging is a skill that improves with practice. Use Claude as a debugging partner, but always strive to understand the root cause and learn from each bug you fix!

Happy debugging! 🐛➡️✨
