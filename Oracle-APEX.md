## Oracle APEX (Application Express)

### Performance Issues with Developing on Release 4.25 ###

> **Report**:  This is related to the speed of serving out pages while developing using the Application Development UI.
> **Question**:  Does performance and response times increase using the new "listener" component in place of running all operations off the Apex database instance itself?  Should the listener be installed on a separate host?

**Comments**:  I have been accustomed to slow load times for applications created on APEX, but I am not sure which is the best choice at this point:
   
   1. Take development efforts offline to put all efforts on setting up a new host and install/configure the new listener?
   2. Continue on with development with the slower load times as I navigate to each page in the development process.

Option (1) would put projects at risk, but if things ran faster for all involved, perhaps we could catch up on lost development time once the listener is online.  Does anyone understand the architecture of Apex well enough to speak to the kind of risk assessment involved?  
 

### Adapting PL/SQL Stored Procedures to APEX with `REF CURSOR`s

> **The Original Code Check-In**: [../uglysql/oracle-apex-refcursors.sql][1]<br>
> **Solution Discussion**:  This was originally sourced from a post to ***StackOverflow.com*** by [user584583][2]<br>

> 1. A link to the asking user's profile:<br>
>    http://stackoverflow.com/users/584583/user584583<br>
> 2. The answering user's (myself) profile is at:<br>
>    http://stackoverflow.com/users/875701/richard-pascual<br>

> **The Original Post:** was licensed by *Creative Commons, Attribution by Share Alike*, Unported:[CC-BY-SA-3.0][2]<br>
> and can be found at: [OP via Stack Overflow][3].<br>


**Modification Discussion**

1. Syntax such as:<br>
   `htp.print('EMPLOYEE NUMBER EMPLOYEE NAME BONUS');`
   are conventions for converting text values to HTML enabled code.  The are not necessary and were removed.<br>
2. Output values need to be provided from the original looping structure to a direct SQL `SELECT` statement.<br>
3. Note:  There may be other approaches to adapting PL/SQL REF CURSOR data outputs for use in Apex.<br>
4. Replace Procedure Declaration to include output REF CURSOR CREATE OR REPLACE PROCEDURE my_proc IS
5. Remove variable references/placeholders used by the OP's procedure call.
6. I returned the table output variables, as they will be needed after all.
7. **Important note**:  A suggested practice is to put a tolerance level within a constant variable.  Removing literals from the SQL code segments improves performance, because it allows the PL/SQL interpreter to reuse the execution plans for multiple consecutive runs of the cursor query.
8. Moved the cursor query and definition to AFTER the begin statement, where it is opened but not closed.  This procedure is called by another wrapper PL/SQL call.



### Initial Data Output (to DBMS_OUTPUT)

    7369 | SMITH | 1000
    7499 | ALLEN | 1000
    7521 | WARD | 1000
    7566 | JONES | 1000
    7654 | MARTIN | 1000
    7698 | BLAKE | 1000
    7782 | CLARK | 1000
    7788 | SCOTT | 1000
    7839 | KING | 1000
    7844 | TURNER | 1000
    7876 | ADAMS | 1000
    7900 | JAMES | 1000
    7902 | FORD | 1000
    7934 | MILLER | 1000
    7934 | MILLER | 2000

    Statement processed.







[1]:https://github.com/richardpascual/uglysql/blob/master/oracle-apex-refcursor.sql
[2]:http://stackoverflow.com/users/584583/user584583
[2]:http://creativecommons.org/licenses/by-sa/3.0/
[3]:http://stackoverflow.com/questions/24633914/moving-from-oracle-web-toolkit-to-apex-4-2
[4]:http://stackoverflow.com/users/875701/richard-pascual

