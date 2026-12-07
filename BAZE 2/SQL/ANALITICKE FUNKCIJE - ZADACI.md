Za svako odeljenje prikazati kumulativni zbir iznosa svih
plata jednakih ili manjih od tekuce plate.

```sql
SELECT department_id, last_name, salary,
    SUM(salary) OVER (PARTITION BY department_id ORDER BY salary RANGE UNBOUNDED PRECEDING) "Kumulativna plata"
    FROM employees;
    /
```
    
U svakom odeljenju prikazati prosek plata dobijen od tekuceg
radnika, prvog kolege zaposlenog neposredno pre i prvog neposredno
posle konkretnog radnika.

```sql
SELECT department_id, last_name, hire_date, salary,
    AVG(salary) OVER (PARTITION BY department_id ORDER BY hire_date ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING) AS "Trazeni prosek"
    FROM employees;
    /
```
    
U svakom odeljenju za svaki iznos plate prebrojati koliko
zaposlenih prima istu ili vecu platu

```sql
SELECT department_id, last_name, salary,
    COUNT(*) OVER (PARTITION BY department_id ORDER BY salary RANGE BETWEEN CURRENT ROW AND UNBOUNDED FOLLOWING) AS "MOV_COUNT"
    FROM employees;
    /
```

Za svakog zaposlenog prikazuje maksimalnu platu koju neki zaposleni
ima kod njegovog (istog) nadredjenog

```sql
SELECT manager_id, last_name, salary,
    MAX(salary) OVER (PARTITION BY manager_id) AS "Maks plata po menadzeru"
    FROM employees;
    /
```
    
Za svakog menadzera prikazati podatke o podredjenom zaposlenom, 
koji najvise zaradjuje.

```sql
SELECT manager_id, last_name, salary
FROM (
    SELECT manager_id, last_name, salary,
        MAX(salary) OVER (PARTITION BY manager_id) AS "Maks plata po menadzeru"
        FROM employees
)
WHERE salary = "Maks plata po menadzeru";
/
```

Odrediti rang zaposlenog po visini plate (opadajuce) i po visini
provizije (rastuce) za sve zaposlene u okviru odeljenja 80

```sql
SELECT department_id, last_name, salary, commission_pct,
    DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC, commission_pct) AS "Dense rank"
    FROM employees
WHERE department_id = 80;
/
```

Prikazati maksimalnu i minimalnu platu u odeljenju 80 od svih zaposlenih
koji po procentu provizije imaju rang prvi

```sql
SELECT
MIN(salary) KEEP (DENSE_RANK FIRST ORDER BY commission_pct) "Najniza",
MAX(salary) KEEP (DENSE_RANK FIRST ORDER BY commission_pct) "Najvisa"
FROM employees
WHERE department_id = 80;
/
```

Za svako odeljenje prikazati po zaposlenom minimalnu platu medju 
zaposlenima koji imaju najmanji procenat provizije i maksimalnu platu
medju zaposlenima koji imaju najvisi procenat provizije.

```sql
SELECT last_name, department_id, salary,
MIN(salary) KEEP (DENSE_RANK FIRST ORDER BY commission_pct)
    OVER (PARTITION BY department_id) "Najniza"
MAX(salary) KEEP (DENSE_RANK FIRST ORDER BY commission_pct)
    OVER (PARTITION BY department_id) "Najvisa"
FROM employees
ORDER BY department_id, salary;
/
```

Za svakog zaposlenog u navedenom odeljenju (PU_CLERK) prikazati
prezime zaposlenog koji je zaposlen neposredno pre i posle
posmatranog zaposlenog

```sql
SELECT last_name, hire_date, salary,
    LAG(last_name, 1, 0) OVER (ORDER BY hire_date) AS "Prethodnik"
    FROM employees
WHERE job_id = 'PU_CLERK';
/
```

Za svakog zaposlenog u navedenom odeljenju (PU_CLERK) prikazati
iznos plate zaposlenog koji je zaposlen drugi nakon posmatranog
zaposlenog.

```sql
SELECT last_name, hire_date, salary,
    LEAD(salary, 2, 0) OVER (ORDER BY hire_date) AS "Drugi sledbenik"
    FROM employees
WHERE job_id = 'PU_CLERK';
/    
```

Svakom zaposlenom dodeliti broj reda u okviru odeljenja, u zavisnosti
od datuma zaposlenja, pocev od najranijeg datuma

```sql
SELECT department_id, last_name, employee_id, ROW_NUMBER()
    OVER (PARTITION BY department_id ORDER BY hire_date) AS "Broj reda - datum"
    FROM employees;
    /
```