Definition 5:
Write a PL/SQL block using a cursor to insert the records of employee in
EMP_BACKUP table for given department number, also raise a user
defined exception NO_DEPT_EXIST when no records are found for
entered DEPT_NO. (Use User Defined Exception)
set serveroutput on;
declare
cursor emp_cur(p_deptno number) is
select * from emp where deptno = p_deptno;

Marwadi University
Faculty of Computer Applications

v_emp emp_cur%rowtype;
v_deptno number := &enter_deptno;
v_count number := 0;
no_dept_exist exception;
begin open
emp_cur(v_deptno);
loop
fetch emp_cur into v_emp;
exit when emp_cur%notfound;
insert into emp_backup values v_emp;
v_count := v_count + 1;
end loop;
close emp_cur;
if v_count = 0 then
raise no_dept_exist;
else dbms_output.put_line('records inserted: ' ||
v_count); end if;
exception
when no_dept_exist then dbms_output.put_line('no
department found with given deptno'); when others then
dbms_output.put_line('error occurred'); end;
/
