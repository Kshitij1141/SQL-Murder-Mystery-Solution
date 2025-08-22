# 🕵️‍♂️ SQL Murder Mystery Game — Complete README Guide 🕵️‍♀️

Welcome to the ultimate **SQL Murder Mystery**!  
Use SQL queries to investigate a murder in SQL City, analyze clues, identify suspects, and solve the case. Perfect for learners and data detectives alike!



![SQL](https://img.shields.io/badge/Skill-SQL-00758F?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Database](https://img.shields.io/badge/Concept-Database-4CAF50?style=for-the-badge&logo=database&logoColor=white)
![Queries](https://img.shields.io/badge/Skill-Query%20Writing-F39C12?style=for-the-badge&logo=sql&logoColor=white)
![Data Analysis](https://img.shields.io/badge/Skill-Data%20Analysis-6f42c1?style=for-the-badge&logo=tableau&logoColor=white)
![Problem Solving](https://img.shields.io/badge/Skill-Problem%20Solving-ff4500?style=for-the-badge&logo=leanpub&logoColor=white)
![Logical Thinking](https://img.shields.io/badge/Skill-Logical%20Thinking-009688?style=for-the-badge&logo=brain&logoColor=white)

---

### 📋 Table of Contents

- [Game Overview](#game-overview)  
- [Database Schema & Indexes](#database-schema--indexes)  
- [Detective Diagram: How Tables Connect](#detective-diagram-how-tables-connect)  
- [Step-by-Step Game Solution & Queries](#step-by-step-game-solution--queries)  
- [Detailed Explanation for SQL Beginners](#detailed-explanation-for-sql-beginners)  
- [Final Suspects & Verdict](#final-suspects--verdict)  
- [Additional Tips & Resources](#additional-tips--resources)  

---

### 🕵️ Game Overview

Imagine yourself as a detective in SQL City, where a murder occurred on January 15, 2018. Your task:  
- Use SQL queries  
- Explore multiple database tables  
- Follow clues step-by-step  
- Identify the murderer and mastermind  
- Submit your solution and close the case!  

Suitable for all skill levels, from new learners to experienced analysts.

---

### 📁 Database Schema & Indexes

| Table                    | Description                                        | Key Fields / Indexes                         |
|--------------------------|--------------------------------------------------|----------------------------------------------|
| `crime_scene_report`      | Crime events and descriptions                      | PK: id, indexed on `date`, `city`, `type`  |
| `person`                 | People details (name, address, license)            | PK: id, FK: license_id                       |
| `interview`              | Interview transcripts linked to people             | FK: person_id                                |
| `get_fit_now_member`     | Gym members with membership info                    | PK: id, indexed on `membership_status`, `id`|
| `get_fit_now_check_in`   | Gym check-in records                                | Indexed on `membership_id`, `check_in_date` |
| `drivers_license`        | Physical traits and vehicle info                     | PK: id, FK: person_id, indexed on `plate_number`|
| `facebook_event_checkin` | Event attendance data                               | Indexed on `person_id`, `event_id`            |
| `facebook_event`         | Social events list                                  | PK: id, indexed on `event_name`              |
| `solution`               | Table to submit guessed murderer & mastermind      | PK: attempt                                  |

---

### 🧩 Step-by-Step Game Solution & Queries

---

### 1️⃣ Crime Scene Report — What happened on January 15, 2018? 🩸

```
SELECT description
FROM crime_scene_report
WHERE date = '20180115'
AND city = 'SQL City'
AND type = 'murder';
```

### Explanation:
- Fetch detailed description of the murder occurring on January 15, 2018, in SQL City.
- Filters narrow table to a single relevant report.
- Uses indexed columns (`date`, `city`, `type`) for fast lookup.

### Expected Output:
- A single text field describing the murder scene, e.g.:  
  > "Victim found in alley with multiple stab wounds. No witnesses nearby."

---

### 2️⃣ Identify Witnesses & Their Interviews 👁️

```
WITH witness1 AS (
SELECT id FROM person
WHERE address_street_name = 'Northwestern Dr'
ORDER BY address_number DESC
LIMIT 1
),
witness2 AS (
SELECT id FROM person
WHERE name LIKE '%Annabel%' AND address_street_name = 'Franklin Ave'
),
witnesses AS (
SELECT *, 1 AS witness FROM witness1
UNION
SELECT *, 2 AS witness FROM witness2
)
SELECT witness, transcript
FROM witnesses
LEFT JOIN interview ON witnesses.id = interview.person_id;
```

### Explanation:
- Locates two witnesses:  
  1. The person living at the highest numbered house on Northwestern Dr.  
  2. The person named Annabel on Franklin Ave.
- Merges those IDs using `UNION` and labels them as witness 1 and 2.
- Retrieves their interview transcripts by joining with the `interview` table.

### Expected Output:
| witness | transcript                                             |
|---------|--------------------------------------------------------|
| 1       | "I heard noises but saw nothing suspicious."           |
| 2       | "I saw a man running away near the crime scene."       |

---

### 3️⃣ Gold Gym Members Checked Into Gym Jan 9, 2018 🏋️‍♂️


```
WITH gym_gold_members AS (
SELECT id FROM get_fit_now_member
WHERE membership_status = 'gold' AND id LIKE '48Z%'
),
checkins AS (
SELECT membership_id FROM get_fit_now_check_in
WHERE check_in_date = '20180109'
),
suspects AS (
SELECT get_fit_now_member.person_id, get_fit_now_member.name
FROM get_fit_now_member
JOIN checkins ON get_fit_now_member.id = checkins.membership_id
WHERE get_fit_now_member.id IN (SELECT id FROM gym_gold_members)
)
SELECT s.person_id, s.name
FROM suspects s
JOIN person p ON s.person_id = p.id;

```

### Explanation:
- Filters gym members with 'gold' status and IDs starting with '48Z%'.
- Finds who from those checked into the gym on January 9, 2018.
- Returns their person IDs and names by joining the `person` table.

### Expected Output:
| person_id | name         |
|-----------|--------------|
| 1054      | Jeremy Bowers|

---

### 4️⃣ Male Gold Member With Car Plate Contains ‘H42W’ 🚗


```
SELECT p.name, d.plate_number, d.gender
FROM get_fit_now_member g
JOIN person p ON g.name = p.name
JOIN drivers_license d ON p.license_id = d.id
WHERE g.membership_status = 'gold'
AND g.id LIKE '48Z%'
AND d.plate_number LIKE '%H42W%'
AND d.gender = 'male';
```

### Explanation:
- Joins gym members, people, and drivers_license tables.
- Filters for male, gold members, with IDs starting '48Z%'.
- Searches for car plates containing 'H42W'.

### Expected Output:
| name          | plate_number | gender |
|---------------|--------------|--------|
| Jeremy Bowers | 7H42W89      | male   |

---

### 5️⃣ Submit Murderer Guess 🕵️‍♂️

```
INSERT INTO solution VALUES (1, 'Jeremy Bowers');
```

### Explanation:
- Records your guess of the murderer’s identity.
- `attempt` number 1 with the name given.

### Expected Output:
- Confirmation of success or failure depending on correctness.

---

### 6️⃣ Mastermind Profile — Female, Red Hair, Tesla Model S 🔴🚗


```
SELECT p.id, p.name, d.hair_color, d.height, d.vehicle_make, d.vehicle_model
FROM person p
JOIN drivers_license d ON p.license_id = d.id
WHERE p.gender = 'female'
AND d.hair_color = 'red'
AND d.height BETWEEN 65 AND 67
AND d.vehicle_make = 'Tesla'
AND d.vehicle_model = 'Model S';
```


### Explanation:
- Filters potential mastermind suspects by physical traits and vehicle.
- Joins person's identity with driver's license for features & car.

### Expected Output:
| id  | name           | hair_color | height | vehicle_make | vehicle_model |
|-----|----------------|------------|--------|--------------|---------------|
| 209 | Miranda Priestly | red        | 66     | Tesla        | Model S       |

---

### 7️⃣ Frequent SQL Symphony Concert Attendees 🎵 (3+ times in December 2017)


```
SELECT person_id, COUNT(*) AS attendance_count
FROM facebook_event_checkin
WHERE event_id = (
SELECT id FROM facebook_event WHERE event_name = 'SQL Symphony Concert' LIMIT 1
)
AND checkin_date BETWEEN '20171201' AND '20171231'
GROUP BY person_id
HAVING attendance_count >= 3;
```

### Explanation:
- Finds all people attending the concert at least 3 times in December 2017.
- Groups by person_id and restricts by event and date range.

### Expected Output:
| person_id |
|-----------|
| 209       |

---

### 8️⃣ Mastermind by Cross-Referencing 🔍


```
WITH mastermind_candidates AS (
SELECT p.id, p.name
FROM person p
JOIN drivers_license d ON p.license_id = d.id
WHERE p.gender = 'female'
AND d.hair_color = 'red'
AND d.height BETWEEN 65 AND 67
AND d.vehicle_make = 'Tesla'
AND d.vehicle_model = 'Model S'
),
frequent_concert_attendees AS (
SELECT person_id
FROM facebook_event_checkin
WHERE event_id = (
SELECT id FROM facebook_event WHERE event_name = 'SQL Symphony Concert' LIMIT 1
)
AND checkin_date BETWEEN '20171201' AND '20171231'
GROUP BY person_id
HAVING COUNT(*) >= 3
)
SELECT mc.name
FROM mastermind_candidates mc
JOIN frequent_concert_attendees fca ON mc.id = fca.person_id;
```


### Explanation:
- Combines physical/vehicle profile with concert attendance.
- Returns mastermind who matches both.

### Expected Output:
| name            |
|-----------------|
| Miranda Priestly |

---

## 📝 Detailed Explanation for SQL Beginners

- **SELECT … FROM … WHERE …:**  
Fetch specific data following criteria.  
- **JOIN:**  
Combine rows from two or more tables based on related columns.  
- **WITH (CTE):**  
Create temporary named results for clean, readable multi-step queries.  
- **GROUP BY / HAVING:**  
Aggregate data and filter groups by conditions.  
- **INSERT INTO:**  
Add new records (like submitting your guess).

---

## 🎯 Final Suspects & Verdict

| Role        | Name             |
|-------------|------------------|
| Murderer    | Jeremy Bowers    |
| Mastermind  | Miranda Priestly |

Your keen detective skills cracked the case! 🕵️‍♂️🕵️‍♀️

---

## 📚 Additional Tips & Resources

- Practice **JOIN** and **WHERE** clauses with simple tables.  
- Use CTEs to make complex SQL easier to read.  
- Explore SQL platforms like [SQLFiddle](http://sqlfiddle.com/) for live practice.

---

*Thank you for playing the SQL Murder Mystery! Keep solving mysteries with SQL!* 🔎💻🩸

















