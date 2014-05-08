#SQL Built-In Functions

##Using Regular Expressions to Parse Delimited Strings (Oracle)
I posted another Gist at [parsing delimited strings](https://gist.github.com/richardpascual/1e67f5886094e3120a49) to detail the problem.  There is a solution for a single string input,
but in some cases we may want to input more than one string at at time.  How could that be done?

     WITH
       test_input as ( 
           select 'b,123,ggh,charlie' as testcol from dual
       ),
       input_subq as (
           select regexp_substr(testcol,'[^,]+', 1, rownum) splitrec
             from test_input
       connect by level <= length (regexp_replace (testcol, '[^,]+')) + 1
       )
   SELECT * 
     FROM input_subq
  
