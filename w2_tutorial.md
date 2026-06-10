# WEEK 2 - TUTORIAL 2

## ACTIVITY

### 1. Identify the Components:
*   *1.1. What are the inputs?*
    *   Age (Integer)
    *   With Adult (Boolean: True / False)
    *   Has Ticket (Boolean: True / False)
*   *1.2. What is the process?*
    *   Check if the user has a valid ticket.
    *   Check if the user's age is 13 or older, OR if they are accompanied by an adult.
    *   If the user has a valid ticket AND meets either the age or the adult accompaniment requirement, entry is allowed. Otherwise, entry is denied.
*   *1.3. What is the output?*
    *   Entry Allowed (Boolean: True / False)

---

### 2. Design the Algorithm 
### The Flow 
![alt text](pic.png)
#### 2.2. The Truth Table

*Answer:*
| Age >= 13 | With Adult | Has Ticket | Entry Allowed |
| :---: | :---: | :---: | :---: |
| True | True | True | *True* |
| True | True | False | *False* |
| True | False | True | *True* |
| True | False | False | *False* |
| False | True | True | *True* |
| False | True | False | *False* |
| False | False | True | *False* |
| False | False | False | *False* |

#### 2.3. Design an Algorithm (The Step-by-Step Solution)
1. Start the program.
2. Prompt the user to input their Age.
3. Prompt the user to confirm if they are accompanied by an adult (With Adult).
4. Prompt the user to confirm if they have a valid ticket (Has Ticket).
5. Check if Has Ticket is True.
    *   If False, deny entry.
    *   If True, proceed to step 6.
6. Check if Age >= 13 OR With Adult is True.
    *   If either condition is met, allow entry.
    *   If neither condition is met, deny entry.
7. Display the result (Entry Allowed / Entry Denied).
8. End the program.

#### 2.4. Create Pseudocode
```text
BEGIN
    INPUT Age
    INPUT With_Adult
    INPUT Has_Ticket

    IF Has_Ticket == True THEN
        IF Age >= 13 OR With_Adult == True THEN
            OUTPUT "Entry Allowed"
        ELSE
            OUTPUT "Entry Denied"
        END IF
    ELSE
        OUTPUT "Entry Denied"
    END IF
END