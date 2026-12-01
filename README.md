# Data Centric Programming Assignment 2026

**FocusLab - Study Analytics**

[Assignment Brief](https://github.com/skooter500/dcp26-assignment/blob/main/dataset_assignment.md)

# Questions

For this assignment, I decided to collect data about my own study habits.

The three main questions I wanted to investigate were:

1. Do I concentrate better studying at home or in the college library?
2. Does the time of day affect how focused I am?
3. Do interruptions and energy levels affect how much work I get done?

I chose these questions because I wanted to see whether my study habits matched how productive I actually felt during different sessions.

# Data Dictionary

I'm using two CSV files to record my data. `study_sessions.csv` contains information about individual study sessions, while `daily_log.csv` records days when I didn't study.

## study_sessions.csv

| Column | Type | Description / Measurement |
|---|---|---|
| date | Text | Date of the session (YYYY-MM-DD) |
| start_time | Text | Time the session started (HH:MM, 24-hour clock) |
| module | Text | College module studied |
| location | Text | Where I studied, such as Home or College Library |
| activity | Text | Type of work, such as revision, coding or practice questions |
| duration_min | Integer | Length of the session in minutes, measured using a timer |
| interruptions | Integer | Number of interruptions lasting at least 10 seconds |
| energy_before | Integer | Energy level before starting, rated from 1 to 5 |
| noise_level | Integer | Noise during the session, rated from 1 to 5 |
| focus_after | Integer | How focused I felt during the session, rated afterwards from 1 to 5 |
| planned_goal | Text | What I planned to complete during the session |
| goal_met | Text | Whether I completed the goal (yes/no) |

## Rating Scales

- **Energy:** 1 = very tired, 5 = very energetic.
- **Noise:** 1 = very quiet, 5 = very noisy.
- **Focus:** 1 = very distracted, 5 = very focused.

I record my planned goal before studying and my focus rating and goal outcome after finishing. I use the same rating scales throughout the project so the results can be compared.

## daily_log.csv

| Column | Type | Description / Measurement |
|---|---|---|
| date | Text | Date when no studying took place (YYYY-MM-DD) |
| session_count | Integer | Always 0 |
| total_minutes | Integer | Always 0 minutes |
| day_type | Text | Always No Study |

I added this file because I realised that recording only completed sessions wouldn't show the days when I didn't study.

A date is only recorded as No Study when I can confirm that I didn't study that day. Unrecorded dates aren't automatically counted as days off.

# Description of the project

FocusLab is a Python application that I built for analysing my own study habits.

The idea came from wanting to understand how I actually spend my study time. I study different modules throughout the week, and some sessions feel much more productive than others. I wanted to see if there were any patterns in my concentration, interruptions, energy levels and study environment.

I collect information about my study sessions and save it in CSV files. The program then loads the data into an SQLite database, runs SQL queries and uses pandas to analyse it.

I also use matplotlib to create graphs showing things such as total study time, differences between modules, session lengths and the relationship between interruptions and focus.

The application has a menu that allows a user to explore the data without having to write SQL queries themselves.

# Instructions for use

The project requires Python 3, pandas and matplotlib.

Download or clone the repository and open a terminal in the project folder.

**1. Install the required libraries:**

```
pip install -r requirements.txt
```

**2. Load the CSV data into SQLite:**

```
python load_data.py
```

This creates `focuslab.db` using the data stored in the CSV files.

**3. Start the application:**

```
python app.py
```

The main menu has the following options:

| Option | Function |
|---|---|
| 1 | Run SQL reports |
| 2 | Filter study sessions by module and location |
| 3 | Run pandas analysis and update charts |
| 4 | View a saved chart |
| 5 | Add today's completed study session |
| 6 | Edit or delete a recorded session |
| 0 | Exit |

Option 3 generates the charts and saves them in the `charts` folder. Option 4 opens a selected chart.

The user can also add completed sessions or correct existing records through the menu.

If either CSV file is changed manually, run `python load_data.py` again to update the database.

**Running the tests:**

```
python test_validation.py
```

**Checking the database:**

```
python check_database.py
```

The database checker displays the number of study sessions, the number of no-study days and whether any dates appear in both tables.

# How it works:

## Collecting and validating the data

The main dataset is stored in `data/study_sessions.csv`, with no-study days stored separately in `data/daily_log.csv`.

`load_data.py` reads both files and checks the records before loading them into SQLite.

The validation includes:

- Checking that dates and times are in the correct format.
- Checking for missing values.
- Making sure durations and interruptions are valid numbers.
- Making sure ratings are between 1 and 5.
- Checking that goal completion is either yes or no.
- Preventing duplicate or overlapping sessions.
- Preventing sessions from crossing midnight.
- Checking that study days don't conflict with no-study days.

If the data passes validation, the database tables are updated.

## SQL queries

`queries.py` contains six SQL reports that examine different parts of the dataset.

They include overall study statistics, total time by module, focus by location, goal completion, unfinished goals and daily study totals.

I used SQL operations including `WHERE`, `GROUP BY`, `ORDER BY`, `COUNT`, `SUM` and `AVG`.

The daily totals query also combines information from the study sessions and no-study days.

## Pandas analysis

`analysis.py` loads the SQLite data into pandas DataFrames.

It calculates total and average study time, compares modules and locations, and looks at focus ratings for different times of day.

I also compare interruptions with focus and starting energy with goal completion.

The program calculates a correlation between interruptions and focus when there is enough variation in the data.


## Charts

The program creates five charts using matplotlib:

1. **Daily Study Time:** Minutes studied each day, including no-study days.

   ![Daily Study Time](charts/daily_study_time.png)

2. **Study Time by Module:** Total minutes spent studying each module.

   ![Study Time by Module](charts/study_time_by_module.png)

3. **Focus and Interruptions:** Average focus rating for different numbers of interruptions.

   ![Focus and Interruptions](charts/focus_and_interruptions.png)

4. **Session Length Distribution:** How session durations are spread out.

   ![Session Length Distribution](charts/session_length_distribution.png)

5. **Interruptions vs Focus:** A scatter plot comparing interruptions with focus ratings.

   ![Interruptions vs Focus](charts/interruptions_vs_focus.png)

These charts are saved as PNG files in the `charts` folder.


## Interactive menu

`app.py` brings the different parts of the program together.

Instead of running separate scripts for every task, the user can choose what they want to do from the menu.

The program also allows users to add, edit and delete study sessions. Changes are checked before being saved, and backups are created when the session CSV is updated through the application.

## Testing

I used Python's `unittest` module to test the data validation and database loading.

There are 15 automated tests covering valid and invalid records, duplicate sessions, overlaps, incorrect ratings, dates and times, database constraints and failed database updates.

The tests use temporary files and databases so they don't change the main study records.

# Data Collection and Reflection

I began the dataset during reading week in October.
I recorded study sessions from 26 October to 30 November 2026, collecting 56 sessions across the different modules. I also recorded 11 confirmed no-study days separately in my daily log.

One decision I made early on was not to use fixed study blocks. Some subjects take longer than others, especially when I'm working through Maths problems or completing programming labs. I wanted to record the actual time spent rather than assume every session would last an hour.

I also added the separate daily log after realising that days without studying would otherwise be missing from the analysis.

My study routine changed unexpectedly in early November because of a knee injury and time spent in hospital. This affected how much studying I could do and made the collection period less consistent than I originally expected.

I kept track of these changes in `collection_diary.md`, as they are important when interpreting the results. A normal college week and a week spent recovering at home aren't necessarily comparable.

One thing I've learned from collecting this data is that keeping consistent records is just as important as analysing them. It's easier to record a session when it finishes than to try to remember the details later.

The collection process has also made me pay more attention to interruptions, how I feel before studying and whether I'm actually completing what I planned.

# Photos

### Study Setup

<img src="images/study_setup.jpeg" alt="My home study setup" width="650">

### Recording Study Data

<img src="images/data_collection.jpeg" alt="Recording my study session data" width="350">

### Studying and Taking Notes

<img src="images/recording_notes.jpeg" alt="Studying and taking notes" width="650">

### Studying in College

<img src="images/college_study.jpeg" alt="My college study environment" width="650">



# Findings

After collecting and analysing my data, I recorded 56 study sessions and 11 no-study days. This gave me 3,605 minutes of study time, with an average session lasting 64.4 minutes. I completed 71.4% of the goals I set before starting each session.

## 1. Does location affect my concentration?

My average focus rating at home was 3.75 out of 5, compared with 5.00 in the college library.

At first, this suggests that I was more focused when studying in the college library. However, I only recorded three sessions there, compared with 53 at home. Because of this difference, I cannot make a fair comparison or conclude that the library is necessarily a better study environment.

## 2. Does the time of day affect my focus?

Morning sessions had the highest average focus rating at 4.04 out of 5. Afternoon sessions averaged 3.65, while evening sessions averaged 3.57.

This suggests that I generally concentrated better during the morning. My focus ratings tended to decrease later in the day, although other factors such as energy levels and interruptions may also have influenced this.

## 3. Do interruptions and energy levels affect productivity?

I found a negative correlation of -0.65 between the number of interruptions and my focus rating.

Sessions with no interruptions had an average focus rating of 5.00, while sessions with three interruptions averaged 3.00. This suggests that interruptions were associated with lower concentration in my recorded sessions.

Energy levels also showed an interesting pattern. When I started a session with an energy rating of 3, I completed 51.6% of my goals. For sessions where my starting energy was rated 4, the completion rate was 100%.

This suggests that starting with more energy may have helped me complete my planned work. However, these results show an association rather than proving that energy or interruptions directly caused the differences.

## 4. Differences between modules

Maths for Data Science had the highest number of recorded sessions, with 21 sessions totalling 1,380 minutes.

Databases followed with 18 sessions and 1,135 minutes. Analytics for Decision Making accounted for 445 minutes, Web Development for 405 minutes, and Data Centric Programming for 240 minutes.

This shows that most of my recorded study time was spent on Maths and Databases during the collection period.

## 5. Limitations

There are a few limitations to my findings.

Firstly, focus and energy ratings are based on my own judgement, so they are subjective. Secondly, the number of sessions recorded in the college library was much smaller than the number recorded at home. Finally, my study routine changed following my knee injury in November, which affected the consistency of my collection period.

These factors are important when interpreting the results. The findings describe patterns in my recorded study sessions rather than proving that the same patterns would apply to everyone.

## 6. Overall conclusion

Overall, collecting and analysing my own study data helped me understand my study habits in more detail. I found that my focus was generally highest in the morning and that sessions with fewer interruptions tended to have higher focus ratings.

The results also showed differences between modules and study locations. Although the dataset has some limitations, it gave me a better understanding of how I organise my study time and which factors appear to influence my concentration.


# List of files in the project

| File/Folder | Purpose |
|---|---|
| `README.md` | Project documentation |
| `collection_diary.md` | My data collection diary |
| `data/study_sessions.csv` | Study session observations |
| `data/daily_log.csv` | Recorded no-study days |
| `load_data.py` | Project code |
| `queries.py` | Project code |
| `analysis.py` | Project code |
| `app.py` | Project code |
| `test_validation.py` | Project testing code |
| `check_database.py` | Project database checker |
| `requirements.txt` | Python dependencies |
| `.gitignore` | Git configuration |
| `charts/` | Charts generated by `analysis.py` |

# References

- [Data Centric Programming Assignment Brief](https://github.com/skooter500/dcp26-assignment/blob/main/dataset_assignment.md)
- [Python Documentation](https://docs.python.org/3/)
- [SQLite documentation for Python](https://docs.python.org/3/library/sqlite3.html)
- [pandas Documentation](https://pandas.pydata.org/docs/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)

# What I am most proud of in the assignment

The part I'm most proud of is getting the different parts of the project working together.

At first, the idea was just to collect my study data and analyse it. I ended up building an application where I can load the data, run SQL queries, generate charts and manage study sessions from one menu.

I'm also happy with the validation and testing. I wanted to make sure mistakes in the CSV wouldn't quietly affect the results or cause problems with the database.

# What I learned

This project gave me a better understanding of how CSV files, SQLite and pandas can work together.

I learned more about validating data before inserting it into a database, writing SQL queries to summarise records and using pandas to compare different parts of a dataset.

I also got more practice with matplotlib, especially choosing graphs that make sense for the data rather than just creating charts for the sake of it.

Another useful part was testing. Writing tests helped me check whether the program would handle incorrect values, duplicate records and database errors properly. I also learned how to create a separate test environment with its own folders, files and temporary databases, so I could test different scenarios without affecting my actual project data. This is something I'll definitely carry forward into future projects.

I also learned that collecting your own data isn't always straightforward. Your routine can change, you can miss days, and you have to think carefully about what the measurements actually mean.

Overall, the project helped me connect what we've covered in Data Centric Programming with something from my own daily life.
