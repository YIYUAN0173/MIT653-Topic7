# Topic 7 Literature Review

## Introduction(Week 4)

When students learn to code, they can get stuck at different points. Some need help deciding what to do next. Others need help understanding an error or finding practice tasks at the right level. Intelligent tutoring systems can give hints, explain errors and adjust practice based on how a student is doing.

## Purpose and Aims(Week 4)

Our review looks at how personalised hints, feedback and adaptive practice affect students' performance and learning in programming. We compare what each type of support does and how the studies measured its effect. We also look at whether students can use what they learned to solve new problems on their own.

### Search Keywords(week 4)

- "intelligent tutoring systems" AND "programming education"
- "data-driven hints" AND "introductory programming"
- "automated feedback" AND "programming assignments"
- "adaptive practice" AND "programming education"

### Sources, Search Platform and Inclusion Criteria(Week 4)

We used Google Scholar to find papers. We included journal articles and conference papers that reported original studies. We also used review papers to understand the wider evidence on intelligent tutoring systems.

For the main discussion, we selected papers about hints, feedback or adaptive practice in programming and related learning tasks. We looked for studies that explained how the support worked and reported results on task performance, learning or feedback quality. We included broader reviews when they helped explain the overall effects of tutoring systems.

## YIYUAN – Personalised Hints
## Reference

Cody, C., Maniktala, M., Lytle, N., Chi, M., & Barnes, T. (2022). The impact of looking further ahead: A comparison of two data-driven unsolicited hint types on performance in an intelligent data-driven logic tutor. International Journal of Artificial Intelligence in Education, 32(2), 263–296. https://doi.org/10.1007/s40593-021-00237-3

Marwan, S., & Price, T. W. (2023). iSnap: Evolution and evaluation of a data-driven hint system for block-based programming. IEEE Transactions on Learning Technologies, 16(3), 399–413. https://doi.org/10.1109/tlt.2022.3223577

Price, T. W., Marwan, S., Winters, M., & Williams, J. J. (2020). An evaluation of data-driven programming hints in a classroom setting. Lecture Notes in Computer Science, 246–251. https://doi.org/10.1007/978-3-030-52240-7_45

## Personalised Hints(Week 4)

| Paper | What the researchers compared | Main finding | Limitation | How it helps our project |
| --- | --- | --- | --- | --- |
| Marwan and Price [6] | Compared enhanced hints in iSnap with a control condition in a block-based programming class. | Students using the enhanced hints did better on some coding tasks. Quiz scores were similar across the groups. | The hints combined several features, so it was hard to tell which one helped. | It shows why we should check both coding task performance and learning when we evaluate hints. |
| Price et al. [8] | Compared Python practice with and without access to hints that students could request. | The study found no clear overall improvement in task performance or learning. | The follow-up tasks were similar to the practice tasks. | It helps us ask whether giving students access to hints is enough to improve learning. |

### Synthesis

The two studies found different results. Enhanced hints helped on some coding tasks, while access to hints alone showed no clear overall benefit in the Python class. Future studies could compare specific hint features and check whether students can solve a different problem without hints.

### Personalised Hints – Summary of Three Papers

| Paper | What the researchers compared | Main findings | Limitation | How it helps our project |
| --- | --- | --- | --- | --- |
| [Cody et al. (2022)](https://doi.org/10.1007/s40593-021-00237-3) | In a logic tutor, one group got hints for the next step. The other group got hints that pointed to a goal a few steps ahead. | The next-step group did better overall. On the final test, the benefit was clearer for students who started with less knowledge. | The study used logic proofs. We still need to test whether the same pattern applies to programming. | We can test whether beginners and more experienced students need different types of hints. |
| [Marwan & Price (2023)](https://doi.org/10.1109/TLT.2022.3223577) | In a block-based programming class, the researchers compared students who could use iSnap’s improved hints with a control group. The hints explained the next step and asked students to explain it in their own words. | Students with hints did better on some coding tasks. The two groups had similar quiz scores. | The study tested several hint features together, so it is hard to tell which feature made the difference. | We can test whether adding a short explanation makes a next-step hint more helpful. |
| [Price et al. (2020)](https://doi.org/10.1007/978-3-030-52240-7_45) | In a study with 241 students, one group could ask for Python hints during practice and the other group worked without hints. | The study found no clear improvement in overall task performance or learning. | The follow-up tasks were similar to the practice tasks. The study mainly checked whether students could apply what they learned right away. | We can test hints on different types of mistakes and check whether students can solve a new problem on their own. |

# Personalised Feedback in Introductory Programming

## Botian LIU – Personalised Feedback

Two students can submit incorrect solutions to the same exercise and need different explanations. This review asks how a tutoring system can identify what went wrong in an individual submission and explain the failure in terms a beginner can use when revising the code.

### Personalised Feedback – Summary of Three Papers

| Paper | What the researchers compared | Main findings | Limitation | How it helps our project |
| --- | --- | --- | --- | --- |
| [Singh et al. (2013)](https://doi.org/10.1145/2491956.2462195) | The researchers used an instructor’s reference solution and rules for common errors to find small changes that would fix incorrect student programs. | The system repaired an average of 64% of incorrect submissions in the benchmark. | The study measured whether the system could find a repair. It did not test whether students understood why their code was wrong. | We can use the student’s own code to identify the specific mistake and explain why it caused the program to fail. |
| [Haldeman et al. (2018)](https://doi.org/10.1145/3159450.3159502) | The researchers identified patterns of failed tests in one semester and used those patterns to give feedback on the following year’s submissions. | Reviewers found that over 91% of messages for one assignment and over 87% for the other fully described the corresponding errors. | The study covered two assignments. New assignments would need their own tests and validation. | We can use several test inputs to distinguish mistakes that produce the same wrong output and give feedback that fits the student’s submission. |
| [Denny et al. (2020)](https://doi.org/10.1145/3341525.3387384) | In a randomised experiment with over 700 participants, the researchers gave students the same faulty code and varied the compiler messages they received. | Beginners debugged faster and rated the messages as more useful when the messages were short, readable, and explained what to try. | The experiment focused on compiler errors. Whether the same approach helps when a program runs but gives the wrong answer needs further testing. | We can write feedback that explains the problem in simple terms and gives the student one clear next step. |

| Paper | What the researchers studied | Main finding | Limitation | How it helps our project |
| --- | --- | --- | --- | --- |
| Haldeman et al. [2] | Used patterns from failed tests to generate feedback on later programming submissions. | More than 91% of messages for one assignment and 87% for another correctly described the errors. | The study covered two assignments. | It shows how a tutor can use failed tests to give feedback about a specific error. |
| Singh et al. [9] | Used a reference solution and rules about common errors to find small changes that could fix incorrect code. | The system found fixes for about 64% of incorrect submissions on average. | The study measured whether the system could find a fix. It did not test whether students understood the error. | It shows how a system can use common mistakes to suggest a fix. |
| Denny et al. [10] | Gave students different compiler error messages while they debugged the same faulty code. | Beginners debugged faster and found the messages more helpful when the wording was clear and suggested a fix. | The study focused on compiler errors. | It shows that the way feedback is written can affect how quickly beginners fix an error. |

## Worked example

Consider an exercise that asks for the largest value in a non-empty list of integers. The following original example shows how feedback changes with the submitted code.

| Submission | Feedback shown after submission |
| --- | --- |
| A starts with `largest = 0` and compares every value with `largest`. | “Your function returned `0` for `[-5, -2]`. The largest value in that list is `-2`. Both numbers are below your starting value of zero, so neither comparison updates it. Try starting with the first item and run the same test again.” |
| B starts with the first value and checks the remaining indices using `range(1, len(values) - 1)`. | “Your function returned `2` for `[2, 7]`. On this input your loop becomes `range(1, 1)`, so it runs zero times and never reads the `7`. Adjust the loop endpoint so it visits the final index, then retry this input.” |

Giving A the second message would send the student looking for a loop error in code that already visits every value. Giving B the first message would recommend an initialisation choice the student has already made. The failed input and the actual code together justify each explanation.

## Synthesis

The studies identify two decisions a tutor must make after submission: which diagnosis the evidence supports and how to communicate it. Singh et al. show how a candidate repair can locate a problem within a student's own solution. Haldeman et al. show how instructors can distinguish recurring mistakes through test design. Denny et al. provide evidence that wording can affect how quickly beginners act on a message. A practical evaluation of personalised feedback should therefore ask both whether the explanation fits the submitted code and whether the student can use it. To investigate learning beyond the immediate fix, a follow-up task could ask the student to predict and explain the result for a new input before running the program.
These papers show two parts of useful feedback. The system has to identify the error, and the student needs to understand the message well enough to act on it. A question for future research is whether students can recognise and fix a similar error on their own.
## References

Denny, P., Prather, J., & Becker, B. A. (2020). Error message readability and novice debugging performance. *Proceedings of the 2020 ACM Conference on Innovation and Technology in Computer Science Education*, 480–486. [DOI](https://doi.org/10.1145/3341525.3387384)

Haldeman, G., Tjang, A., Babes-Vroman, M., Bartos, S., Shah, J., Yucht, D., & Nguyen, T. D. (2018). Providing meaningful feedback for autograding of programming assignments. *Proceedings of the 49th ACM Technical Symposium on Computer Science Education*. [DOI](https://doi.org/10.1145/3159450.3159502)

Singh, R., Gulwani, S., & Solar-Lezama, A. (2013). Automated feedback generation for introductory programming assignments. *Proceedings of the 34th ACM SIGPLAN Conference on Programming Language Design and Implementation*, 15–26. [DOI](https://doi.org/10.1145/2491956.2462195)

## Adaptive Practice

### Yu WANG – Adaptive Practice

Adaptive practice means that an intelligent tutoring system adjusts the difficulty or type of practice based on a student's knowledge or performance. The three studies below examine this idea in SQL and programming tutors.

| Paper | What the researchers compared | Main findings | Limitation | How it helps our project |
|---|---|---|---|---|
| [Mitrovic and Martin (2004)](https://doi.org/10.1007/978-3-540-27780-4_22) | Compared teacher-set problem difficulty with difficulty calculated dynamically from each student's knowledge model in SQL-Tutor. | Dynamic selection worked well for a wider range of student abilities. Static difficulty suited intermediate students better, but was less suitable for beginners and advanced students. | The study was voluntary and limited to SQL-Tutor, so motivation and subject area may limit how widely the results can be applied. | It shows how an ITS can use a student's knowledge to choose the difficulty of the next practice problem. |
| [Shareghi Najar et al. (2016)](https://doi.org/10.1007/s11257-016-9181-y) | Compared a fixed sequence of worked examples and problem-solving tasks with an adaptive sequence that selected worked examples, faded examples, or problems based on students’ previous performance and need for help. | Students using the adaptive strategy learned more and spent less time overall. Novices learned the same amount in less time, while advanced students learned more. | The study involved 48 students in one SQL course, so the results may differ in other courses. | It shows that an ITS can adapt the type of practice activity, as well as its difficulty, to a student's needs. |
| [Chrysafiadi et al. (2023)](https://doi.org/10.1007/s10639-022-11444-3) | Evaluated a fuzzy-based programming tutor with 70 students and compared it with a similar tutor without the fuzzy mechanism, used by another 70 students. | The fuzzy-based tutor improved learning outcomes and recommendation accuracy, and students reached learning goals with fewer interactions. | The students were Informatics undergraduates at one Greek university, so the results may not apply to all programming courses or learner groups. | It provides programming-related evidence that adapting lessons to students’ knowledge can support learning and make practice more efficient. |

### Synthesis

The studies adapt practice in different ways: Mitrovic and Martin adjusted problem difficulty, Shareghi Najar et al. selected different types of learning activities, and Chrysafiadi et al. adapted the lesson sequence using a model of students’ knowledge. Overall, the findings support matching practice to a learner’s needs. However, the studies used different systems and focused on SQL or one university programming course. More research across subjects and student groups is needed before the same results can be expected from all intelligent tutoring systems (Mitrovic & Martin, 2004; Shareghi Najar et al., 2016; Chrysafiadi et al., 2023). Future studies could also check whether students can use what they learned to solve new problems on their own.
### References

Mitrovic, A., & Martin, B. (2004). Evaluating adaptive problem selection. In P. De Bra and W. Nejdl (Eds.), *Adaptive Hypermedia and Adaptive Web-Based Systems* (pp. 185–194). Springer. [DOI](https://doi.org/10.1007/978-3-540-27780-4_22)

Shareghi Najar, A., Mitrovic, A., & McLaren, B. M. (2016). Learning with intelligent tutors and worked examples: Selecting learning activities adaptively leads to better learning outcomes than a fixed curriculum. *User Modeling and User-Adapted Interaction, 26*(5), 459–491. [DOI](https://doi.org/10.1007/s11257-016-9181-y)

Chrysafiadi, K., Virvou, M., Tsihrintzis, G. A., & Hatzilygeroudis, I. (2023). Evaluating the user’s experience, adaptivity and learning outcomes of a fuzzy-based intelligent tutoring system for computer programming for academic students in Greece. *Education and Information Technologies, 28*, 6453–6483. [DOI](https://doi.org/10.1007/s10639-022-11444-3)

# Overall Effectiveness of Intelligent Tutoring Systems

### Efe Eren Zanbak - Overall Effectiveness of Intelligent Tutoring Systems

**Research Question:** How effective are Intelligent Tutoring Systems (ITS) in improving student learning outcomes compared to traditional methods?
### Overview of the Theme

This theme brings together studies that evaluate the overall effectiveness of intelligent tutoring systems (ITS) compared with traditional classroom instruction and human tutoring. Unlike the other themes, which focus on specific features such as hints, feedback, or adaptive practice, this theme takes a broader view and asks whether ITS can improve learning outcomes in general and under what conditions. This theme directly addresses the group's research question: how effective are ITS in improving student learning outcomes compared with traditional methods?

### Literature Analysis Table

| # | Author(s) & Year | Title & Journal | Key Findings | Methodology | Research Gap / Challenge | Contribution to Our Topic |
|---|---|---|---|---|---|---|
| 1 | Leite, W. L., Zhang, H., Rana, S., et al. (2026) | Do Intelligent Tutoring Systems Benefit K-12 Students? A Meta-Analysis and Evaluation of Heterogeneity of Treatment Effects in the U.S. (*Journal of Research on Educational Effectiveness*) | ITS significantly benefit K-12 students, but the effectiveness varies greatly depending on how the system is implemented and the student demographics. | Meta-Analysis | The study highlights a "heterogeneity of treatment effects," meaning we still don't know exactly which specific student groups benefit the most. | Provides the most recent quantitative evidence that ITS are effective for younger students (K-12). |
| 2 | VanLehn, K. (2011) | The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems, and Other Tutoring Systems. (*Educational Psychologist*) | ITS are highly effective and almost as good as human tutors, and significantly better than traditional classroom instruction. | Meta-Analysis | The study calls for more research into *why* ITS work and how to improve their pedagogical strategies to match human tutors perfectly. | Serves as the foundational theory proving that ITS have a strong positive impact on learning outcomes globally. |
| 3 | Zerkouk, M., Mihoubi, M., & Chikhaoui, B. (2025) | A Comprehensive Review of AI-based Intelligent Tutoring Systems: Applications and Challenges (*Journal of Computers in Education*) | While AI-based ITS are advancing rapidly, they still face challenges in student engagement, emotional recognition, and adapting to diverse learning styles. | Systematic Review | Technical and pedagogical challenges remain; the systems often lack emotional intelligence and can fail to keep students motivated long-term. | Highlights the key limitations and challenges, showing that the "overall effectiveness" is not guaranteed and depends on overcoming current AI limitations. |
| Paper | What the researchers studied | Main finding | Limitation | How it helps our project |
| --- | --- | --- | --- | --- |
| Leite et al. [18] | Combined results from studies of intelligent tutoring systems in U.S. K–12 schools. | The systems had a positive effect on learning overall, but the size of the benefit varied across studies. | The studies focused on K–12 students, so the results may differ in university programming courses. | It gives us a wider view of how tutoring systems can affect learning and why the results may vary between groups. |
| VanLehn [19] | Reviewed studies comparing human tutoring with different types of computer tutoring. | Step-based intelligent tutors showed learning gains close to those reported for one-to-one human tutoring. | The review leaves open which tutoring features explain the gains. | It helps us discuss why the way a tutor guides students through a task may matter. |

### Leite et al. (2026)

Leite et al. (2026) conducted a meta-analysis of studies involving K-12 students in the United States to examine whether ITS benefit learning and how treatment effects vary across groups. The meta-analytic methodology allowed the authors to combine results from many studies and to test the heterogeneity of treatment effects. The findings indicated that ITS generally had a positive effect on student learning, but the size of the effect varied depending on how the system was implemented and on student characteristics. The main limitation is that the study focused on K-12 students in U.S. schools, so the results may not directly transfer to university-level programming courses.

### VanLehn (2011)

VanLehn (2011) reviewed and compared human tutoring, ITS, and other tutoring systems. This review is important because it provides a baseline for judging how effective ITS are relative to the best possible alternative, namely one-to-one human tutoring. The findings showed that ITS are highly effective, close to the level of human tutors, and generally more effective than traditional classroom instruction. However, VanLehn noted that the field still lacks clear evidence about which specific features of tutoring systems explain their effectiveness, so more research is needed on the mechanisms behind these effects.

### Zerkouk et al. (2025)

Zerkouk et al. (2025) provided a comprehensive review of AI-based intelligent tutoring systems and discussed their applications and challenges. The review highlighted that although ITS are advancing quickly, they still face challenges in sustaining student engagement, recognising learner emotions, and adapting to diverse learner needs. These challenges suggest that the overall effectiveness of ITS is not guaranteed and depends on how well the system addresses motivational and emotional factors, not only cognitive ones.




### Synthesis

A common theme is matching support to what students need. Hints can suggest a next step, feedback can explain an error, and adaptive practice can change the difficulty or type of activity. Some studies found that students did better during practice. We still need to know whether students can use what they learned to solve a new programming problem without help.Taken together, these three studies suggest that ITS are generally effective in improving learning outcomes and that they can approach the effectiveness of human tutoring while outperforming traditional classroom instruction. However, the evidence also shows that effectiveness is not uniform: it varies by implementation, learner group, and the system's ability to sustain engagement.For this project, this theme provides the overall answer to the researchquestion — ITS are effective compared with traditional methods — while also pointing to important conditions and limitations.

### Contribution to the Research Question

This theme directly addresses the research question by showing that ITS can
improve student learning outcomes compared with traditional methods, but that
the effect depends on context. It also identifies a research gap: more work is
needed to understand how motivational and emotional support features influence
overall effectiveness, especially for university-level programming learners.

### Key Insights for Overall Effectiveness
*   **Improved Learning Outcomes:** The literature confirms that ITS generally have a strong positive effect on student grades compared to traditional settings.
*   **Variability:** Effectiveness varies based on the subject, implementation, and student demographics.
*   **Human-AI Comparison:** ITS are excellent, but they still have slight limitations compared to the best human tutors (especially in emotional support and motivation).

### References
Leite, W. L., Zhang, H., Rana, S., Hao, Y., Busch, A. H., Kong, L., & Kuang, H. (2026). Do Intelligent Tutoring Systems Benefit K-12 Students? A Meta-Analysis and Evaluation of Heterogeneity of Treatment Effects in the U.S. *Journal of Research on Educational Effectiveness*. https://doi.org/10.1080/19345747.2026.2736856

VanLehn, K. (2011). The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems. *Educational Psychologist*, *46*(4), 197-221.

Zerkouk, M., Mihoubi, M., & Chikhaoui, B. (2025). A Comprehensive Review of AI-based Intelligent Tutoring Systems: Applications and Challenges. *Journal of Computers in Education*. https://doi.org/10.48550/arXiv.2507.18882

---

## Concept Matrix of the 12 Core Studies

| Paper | Theme | What the study examined | Main finding | Limitation or research gap | Reviewed by |
|---|---|---|---|---|---|
| Cody et al. (2022) | Personalised Hints | Compared next-step hints with hints that pointed several steps ahead in a logic tutor. | Students receiving next-step hints performed better overall. The final-test benefit was clearer for students with lower prior knowledge. | The study used logic proofs. Whether the same pattern applies to programming remains unclear. | Yiyuan Zhang |
| Marwan and Price (2023) | Personalised Hints | Compared enhanced iSnap hints with a control condition in a block-based programming class. | Students with enhanced hints performed better on some coding tasks. Quiz scores were similar across groups. | The study tested several hint features together, making it difficult to isolate the effect of each feature. | Yiyuan Zhang |
| Price et al. (2020) | Personalised Hints | Compared Python practice with and without access to on-demand hints. | Access to hints produced no clear overall improvement in task performance or learning. | The follow-up tasks resembled the practice tasks, limiting what the study could show about transfer to different problems. | Yiyuan Zhang |
| Singh et al. (2013) | Personalised Feedback | Used a reference solution and rules for common errors to find repairs for incorrect programs. | The system found repairs for an average of 64% of incorrect submissions in the benchmark. | The study measured repair success. Whether students understood their errors remained unclear. | Botian Liu |
| Haldeman et al. (2018) | Personalised Feedback | Used patterns from failed tests in earlier submissions to generate feedback for later submissions. | More than 91% of messages for one assignment and more than 87% for the other fully described the corresponding errors. | The study covered two assignments. New assignments would require further validation. | Botian Liu |
| Denny et al. (2020) | Personalised Feedback | Compared different compiler error messages in a randomised debugging experiment. | Beginners debugged faster and found messages more helpful when the wording was clear and suggested a fix. | The study focused on compiler errors. Further research could test whether similar messages help with logic errors. | Botian Liu |
| Mitrovic and Martin (2004) | Adaptive Practice | Compared teacher-set difficulty with difficulty adapted to each student's knowledge in SQL-Tutor. | Dynamic selection worked across a wider range of abilities, while fixed difficulty suited intermediate students better. | Participation was voluntary, and the study used a single SQL tutor. | Yu Wang |
| Shareghi Najar et al. (2016) | Adaptive Practice | Compared a fixed sequence with adaptive selection of worked examples, faded examples and problem-solving tasks. | The adaptive group learned more overall and spent less time. Beginners learned a similar amount in less time, while advanced learners learned more. | The study involved 48 students in one SQL course. | Yu Wang |
| Chrysafiadi et al. (2023) | Adaptive Practice | Compared a programming tutor with and without a fuzzy adaptation mechanism. | The adaptive tutor improved learning outcomes and recommendation accuracy. Students reached their goals with fewer interactions. | Participants were informatics undergraduates at one university. | Yu Wang |
| Leite et al. (2026) | Overall Effectiveness and Limitations | Analysed the effects of intelligent tutoring systems across studies involving K–12 students in the United States. | Intelligent tutoring systems had a positive overall effect on learning, with results varying across studies. | The variation makes it difficult to determine which learners benefit most and under what conditions. | Efe Eren Zanbak |
| VanLehn (2011) | Overall Effectiveness and Limitations | Reviewed evidence comparing human tutoring with different types of computer tutoring. | Step-based intelligent tutoring systems showed learning effects close to those reported for individual human tutoring. | Further research is needed to establish which tutoring features account for these effects. | Efe Eren Zanbak |
| Zerkouk et al. (2025) | Overall Effectiveness and Limitations | Reviewed applications and challenges of AI-based intelligent tutoring systems. | The review identified ongoing challenges in sustaining engagement, recognising learner emotions and adapting to diverse needs. | How to sustain student motivation over time remains an open question. | Efe Eren Zanbak |

## Group Summary – Common Themes

| Common theme | Papers | What the papers show |
| --- | --- | --- |
| Match support to student needs | Cody et al. (2022), Singh et al. (2013), Haldeman et al. (2018), Mitrovic & Martin (2004), Shareghi Najar et al. (2016), Chrysafiadi et al. (2023) | Tutors can use students’ prior knowledge, coding errors, or need for help to tailor hints, feedback, and practice tasks. |
| Give a clear next action | Cody et al. (2022), Marwan & Price (2023), Denny et al. (2020) | A specific next step or a short explanation can help students decide what to try when they get stuck. |
| Check performance and learning | Marwan & Price (2023), Price et al. (2020), Shareghi Najar et al. (2016), Chrysafiadi et al. (2023) | The studies report mixed results. A tutor may help students complete a practice task, so it is also worth checking whether they can solve a new problem independently. |
| Overall effectiveness and limitations | Leite et al. (2026), VanLehn (2011), Zerkouk et al. (2025) | Intelligent tutoring systems can improve learning outcomes, although results vary by learner group and implementation. Sustaining engagement and providing emotional support remain challenges. |


## Group Literature Map

```mermaid
flowchart TD
    Topic["Topic 7 Literature Review"]

    Topic --> Needs["Match support to student needs"]
    Topic --> Action["Give a clear next action"]
    Topic --> Learning["Check performance and learning"]
    Topic --> Effectiveness["Overall effectiveness and limitations"]

    Needs --> NeedsPapers["Cody et al. (2022), Singh et al. (2013), Haldeman et al. (2018), Mitrovic and Martin (2004), Shareghi Najar et al. (2016), Chrysafiadi et al. (2023)"]
    Action --> ActionPapers["Cody et al. (2022), Marwan and Price (2023), Denny et al. (2020)"]
    Learning --> LearningPapers["Marwan and Price (2023), Price et al. (2020), Shareghi Najar et al. (2016), Chrysafiadi et al. (2023)"]
    Effectiveness --> EffectivenessPapers["Leite et al. (2026), VanLehn (2011), Zerkouk et al. (2025)"]
```

## References

[2] G. Haldeman, A. Tjang, M. Babeş-Vroman, S. Bartos, J. Shah, D. Yucht, and T. D. Nguyen, “Providing meaningful feedback for autograding of programming assignments,” in *Proc. 49th ACM Tech. Symp. Comput. Sci. Educ. (SIGCSE)*, 2018, pp. 278–283, doi: 10.1145/3159450.3159502.

[3] A. Mitrovic and B. Martin, “Evaluating adaptive problem selection,” *Adaptive Hypermedia and Adaptive Web-Based Systems*, pp. 185–194, 2004, doi: 10.1007/978-3-540-27780-4_22.

[4] A. Shareghi Najar, A. Mitrovic, and B. M. McLaren, “Learning with intelligent tutors and worked examples: selecting learning activities adaptively leads to better learning outcomes than a fixed curriculum,” *User Model. User-Adapt. Interact.*, vol. 26, no. 5, pp. 459–491, 2016, doi: 10.1007/s11257-016-9181-y.

[5] C. Cody, M. Maniktala, N. Lytle, M. Chi, and T. Barnes, “The impact of looking further ahead: a comparison of two data-driven unsolicited hint types on performance in an intelligent data-driven logic tutor,” *Int. J. Artif. Intell. Educ.*, vol. 32, no. 2, pp. 263–296, Jun. 2022, doi: 10.1007/s40593-021-00237-3.

[6] S. Marwan and T. W. Price, “iSnap: evolution and evaluation of a data-driven hint system for block-based programming,” *IEEE Trans. Learn. Technol.*, vol. 16, no. 3, pp. 399–413, Jun. 2023, doi: 10.1109/TLT.2022.3223577.

[8] T. W. Price, S. Marwan, M. Winters, and J. J. Williams, “An evaluation of data-driven programming hints in a classroom setting,” *Lecture Notes in Computer Science*, pp. 246–251, 2020, doi: 10.1007/978-3-030-52240-7_45.

[9] R. Singh, S. Gulwani, and A. Solar-Lezama, “Automated feedback generation for introductory programming assignments,” in *Proc. 34th ACM SIGPLAN Conf. Program. Lang. Design Implement. (PLDI)*, 2013, pp. 15–26, doi: 10.1145/2491956.2462195.

[10] P. Denny, J. Prather, and B. A. Becker, “Error message readability and novice debugging performance,” in *Proc. 2020 ACM Conf. Innov. Technol. Comput. Sci. Educ. (ITiCSE)*, pp. 480–486, doi: 10.1145/3341525.3387384.

[11] K. Chrysafiadi, M. Virvou, G. A. Tsihrintzis, and I. Hatzilygeroudis, “Evaluating the user’s experience, adaptivity and learning outcomes of a fuzzy-based intelligent tutoring system for computer programming for academic students in Greece,” *Educ. Inf. Technol.*, vol. 28, pp. 6453–6483, 2023, doi: 10.1007/s10639-022-11444-3.

[18] W. L. Leite et al., “Do intelligent tutoring systems benefit K-12 students? A meta-analysis and evaluation of heterogeneity of treatment effects in the U.S.,” *J. Res. Educ. Eff.*, early access, Nov. 6, 2026, doi: 10.1080/19345747.2026.2736856.

[19] K. VanLehn, “The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems,” *Educ. Psychol.*, vol. 46, no. 4, pp. 197–221, 2011, doi: 10.1080/00461520.2011.611369.

[20] M. Zerkouk, M. Mihoubi, and B. Chikhaoui, “A comprehensive review of AI-based intelligent tutoring systems: Applications and challenges,” 2025, arXiv:2507.18882, doi: 10.48550/arXiv.2507.18882.
