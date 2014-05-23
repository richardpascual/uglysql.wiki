#SQL Built-In Functions

##Using Regular Expressions to Parse Delimited Strings (Oracle)
I posted another Gist at [parsing delimited strings](https://gist.github.com/richardpascual/1e67f5886094e3120a49) to detail the problem.  The original formula looks like:

     regexp_substr (str, '[^,]+', 1, rownum)

In some cases we may want to input more than one string at at time.  How could that be done?

     [SQL Fiddle][1]

**Oracle 11g R2 Schema Setup**:

       
    CREATE TABLE tbl_record_test as
          select 'id,col1,col2,col3' as testcol from dual
          union all
          select 'a,123,rgt,alpha' as testcol from dual
          union all
          select 'b,123,ggh,charlie' as testcol from dual
          union all
          select 'b,123,ggh,charlie' as testcol from dual
          union all
          select 'c,222,jjk,delta' as testcol from dual
          union all
          select 'd,241,bnn,bravo' as testcol from dual;
    
    CREATE TABLE tbl_record_insert as
          select testcol as id, testcol as col1, testcol as col2, testcol as col3
          from tbl_record_test
          where 1= 2;

**Query 1**:

    select 
    regexp_substr(testcol,'[^,]+', 1) as id,
    regexp_substr(testcol,'[^,]+', 2) as col1,
    regexp_substr(testcol,'[^,]+', 3) as col2,
    regexp_substr(testcol,'[^,]+', 4) as col3
    
    from tbl_record_test

**[Results][2]**:
    
    | ID | COL1 | COL2 | COL3 |
    |----|------|------|------|
    | id |    d | col1 | col1 |
    |  a |  123 |  123 |   23 |
    |  b |  123 |  123 |   23 |
    |  b |  123 |  123 |   23 |
    |  c |  222 |  222 |   22 |
    |  d |  241 |  241 |   41 |



  [1]: http://sqlfiddle.com/#!4/ff745/5

  [2]: http://sqlfiddle.com/#!4/ff745/5/0
  
