# Live Templates
- In Settings, go to Live Templates
- Add a new template with the abbreviation "xxx"

## Template for inserting the current date and time
~~~yaml
Abbreviation: .date
Template Text: $date$

Variables: 

    Name    |   Expression
------------|----------------------------
    date    |   date("yyyy-MM-dd HH:mm")
~~~
