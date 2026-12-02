# Topic 7 Literature Review
## YIYUAN – Personalised Hints
## Reference

Cody, C., Maniktala, M., Lytle, N., Chi, M., & Barnes, T. (2022). The impact of looking further ahead: A comparison of two data-driven unsolicited hint types on performance in an intelligent data-driven logic tutor. International Journal of Artificial Intelligence in Education, 32(2), 263–296. https://doi.org/10.1007/s40593-021-00237-3

Marwan, S., & Price, T. W. (2023). iSnap: Evolution and evaluation of a data-driven hint system for block-based programming. IEEE Transactions on Learning Technologies, 16(3), 399–413. https://doi.org/10.1109/tlt.2022.3223577

Price, T. W., Marwan, S., Winters, M., & Williams, J. J. (2020). An evaluation of data-driven programming hints in a classroom setting. Lecture Notes in Computer Science, 246–251. https://doi.org/10.1007/978-3-030-52240-7_45

### Personalised Hints – Summary of Three Papers

| Paper | What the researchers compared | Main findings | Limitation | How it helps our project |
| --- | --- | --- | --- | --- |
| [Cody et al. (2022)](https://doi.org/10.1007/s40593-021-00237-3) | In a logic tutor, one group got hints for the next step. The other group got hints that pointed to a goal a few steps ahead. | The next-step group did better overall. On the final test, the benefit was clearer for students who started with less knowledge. | The study used logic proofs. We still need to test whether the same pattern applies to programming. | We can test whether beginners and more experienced students need different types of hints. |
| [Marwan & Price (2023)](https://doi.org/10.1109/TLT.2022.3223577) | In a block-based programming class, the researchers compared students who could use iSnap’s improved hints with a control group. The hints explained the next step and asked students to explain it in their own words. | Students with hints did better on some coding tasks. The two groups had similar quiz scores. | The study tested several hint features together, so it is hard to tell which feature made the difference. | We can test whether adding a short explanation makes a next-step hint more helpful. |
| [Price et al. (2020)](https://doi.org/10.1007/978-3-030-52240-7_45) | In a study with 241 students, one group could ask for Python hints during practice and the other group worked without hints. | The study found no clear improvement in overall task performance or learning. | The follow-up tasks were similar to the practice tasks. The study mainly checked whether students could apply what they learned right away. | We can test hints on different types of mistakes and check whether students can solve a new problem on their own. |

# Personalised Feedback in Introductory Programming

## Botian LIU – Personalised Feedback

Two students can submit incorrect solutions to the same exercise and need different explanations. This review asks how a tutoring system can identify what went wrong in an individual submission and explain the failure in terms a beginner can use when revising the code.

## Reading notes

### 1. Diagnosing an error in the student's own code

Singh et al. (2013) combined an instructor's reference solution with rules describing common programming errors. Their system searched for a small change to the student's program that would make its behaviour match the reference solution. Across the benchmark, the method could repair an average of 64% of incorrect submissions. A tutor could use such a repair to explain which expression or condition caused a particular submission to fail while preserving the student's approach. The result measures the system's ability to find a repair. Whether students could explain the error after receiving feedback is a separate question. [Full paper](https://people.csail.mit.edu/asolar/papers/SinghGS13.pdf)

### 2. Using test results to distinguish common mistakes

Haldeman et al. (2018) designed tests around the skills required by two introductory assignments. They used one semester's submissions to identify patterns of failed tests and associate each pattern with feedback, then applied those patterns to the following year's submissions. Four authors reviewed the resulting messages. For the two assignments, respectively, over 91% and over 87% of messages fully described the errors in the corresponding submission. This approach gives instructors a reason to test several deliberately chosen inputs: a single wrong output may have more than one cause. The findings concern diagnostic accuracy on two assignments, so a new assignment would need its own tests and validation. [Full paper](https://wordpress.cs.rutgers.edu/panic-lab-cs-rutgers-edu/wp-content/uploads/sites/26/2018/10/haldeman.sigcse.2018.pdf)

### 3. Writing an explanation a beginner can act on

Denny et al. (2020) isolated the effect of message design by giving students the same faulty code. In a randomised experiment with over 700 participants, beginners learning a new language debugged more quickly and rated the messages as more useful when they received short, readable compiler messages with guidance on resolving the error. For a tutor, this finding informs what happens after diagnosis: name the operation that failed and give the student one concrete action to try. The experiment examined compiler errors. Applying that design to feedback about a program that runs but produces the wrong answer is a design inference. [Publisher's article](https://doi.org/10.1145/3341525.3387384)

## Worked example

Consider an exercise that asks for the largest value in a non-empty list of integers. The following original example shows how feedback changes with the submitted code.

| Submission | Feedback shown after submission |
| --- | --- |
| A starts with `largest = 0` and compares every value with `largest`. | “Your function returned `0` for `[-5, -2]`. The largest value in that list is `-2`. Both numbers are below your starting value of zero, so neither comparison updates it. Try starting with the first item and run the same test again.” |
| B starts with the first value and checks the remaining indices using `range(1, len(values) - 1)`. | “Your function returned `2` for `[2, 7]`. On this input your loop becomes `range(1, 1)`, so it runs zero times and never reads the `7`. Adjust the loop endpoint so it visits the final index, then retry this input.” |

Giving A the second message would send the student looking for a loop error in code that already visits every value. Giving B the first message would recommend an initialisation choice the student has already made. The failed input and the actual code together justify each explanation.

## Synthesis

The studies identify two decisions a tutor must make after submission: which diagnosis the evidence supports and how to communicate it. Singh et al. show how a candidate repair can locate a problem within a student's own solution. Haldeman et al. show how instructors can distinguish recurring mistakes through test design. Denny et al. provide evidence that wording can affect how quickly beginners act on a message. A practical evaluation of personalised feedback should therefore ask both whether the explanation fits the submitted code and whether the student can use it. To investigate learning beyond the immediate fix, a follow-up task could ask the student to predict and explain the result for a new input before running the program.

## References

Denny, P., Prather, J., & Becker, B. A. (2020). Error message readability and novice debugging performance. *Proceedings of the 2020 ACM Conference on Innovation and Technology in Computer Science Education*, 480–486. [DOI](https://doi.org/10.1145/3341525.3387384)

Haldeman, G., Tjang, A., Babes-Vroman, M., Bartos, S., Shah, J., Yucht, D., & Nguyen, T. D. (2018). Providing meaningful feedback for autograding of programming assignments. *Proceedings of the 49th ACM Technical Symposium on Computer Science Education*. [DOI](https://doi.org/10.1145/3159450.3159502)

Singh, R., Gulwani, S., & Solar-Lezama, A. (2013). Automated feedback generation for introductory programming assignments. *Proceedings of the 34th ACM SIGPLAN Conference on Programming Language Design and Implementation*, 15–26. [DOI](https://doi.org/10.1145/2491956.2462195)

## Adaptive Practice

### Yu WANG – Adaptive Practice

| Paper | Method | Main finding | Limitation | Theme |
|---|---|---|---|---|
| Mitrovic and Martin (2004) | Compared fixed problem difficulty with problem selection based on students' knowledge in SQL-Tutor. | Adaptive selection suited students with different ability levels, while fixed difficulty worked better for intermediate students. | The study focused on SQL, and voluntary system use may have affected the results. | Adapting practice to students’ needs |
| Shareghi Najar et al. (2016) | Compared a fixed activity order with an adaptive order in SQL-Tutor, based on how much help students needed. | The adaptive group learned more and spent less time using the system. | The study was short and focused on one university database course. | Adapting practice to students’ needs |
| Chrysafiadi et al. (2023) | Compared a fuzzy-based programming tutor with a similar system without this feature. It included 140 undergraduate students and lasted six weeks. | Students using the fuzzy-based tutor had better learning results and needed fewer interactions. | The study focused on programming students at one university. | Adapting practice to students’ needs |

### References

Mitrovic, A., & Martin, B. (2004). Evaluating adaptive problem selection. In P. De Bra and W. Nejdl (Eds.), *Adaptive Hypermedia and Adaptive Web-Based Systems* (pp. 185–194). Springer. [DOI](https://doi.org/10.1007/978-3-540-27780-4_22)

Shareghi Najar, A., Mitrovic, A., & McLaren, B. M. (2016). Learning with intelligent tutors and worked examples: Selecting learning activities adaptively leads to better learning outcomes than a fixed curriculum. *User Modeling and User-Adapted Interaction, 26*(5), 459–491. [DOI](https://doi.org/10.1007/s11257-016-9181-y)

Chrysafiadi, K., Virvou, M., Tsihrintzis, G. A., & Hatzilygeroudis, I. (2023). Evaluating the user’s experience, adaptivity and learning outcomes of a fuzzy-based intelligent tutoring system for computer programming for academic students in Greece. *Education and Information Technologies, 28*, 6453–6483. [DOI](https://doi.org/10.1007/s10639-022-11444-3)


# Overall Effectiveness of Intelligent Tutoring Systems

### Efe Eren Zanbak - Overall Effectiveness of Intelligent Tutoring Systems

**Research Question:** How effective are Intelligent Tutoring Systems (ITS) in improving student learning outcomes compared to traditional methods?

### Literature Analysis Table

| # | Author(s) & Year | Title & Journal | Key Findings | Methodology | Research Gap / Challenge | Contribution to Our Topic |
|---|---|---|---|---|---|---|
| 1 | Leite, W. L., Zhang, H., Rana, S., et al. (2026) | Do Intelligent Tutoring Systems Benefit K-12 Students? A Meta-Analysis and Evaluation of Heterogeneity of Treatment Effects in the U.S. (*Journal of Research on Educational Effectiveness*) | ITS significantly benefit K-12 students, but the effectiveness varies greatly depending on how the system is implemented and the student demographics. | Meta-Analysis | The study highlights a "heterogeneity of treatment effects," meaning we still don't know exactly which specific student groups benefit the most. | Provides the most recent quantitative evidence that ITS are effective for younger students (K-12). |
| 2 | VanLehn, K. (2011) | The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems, and Other Tutoring Systems. (*Educational Psychologist*) | ITS are highly effective and almost as good as human tutors, and significantly better than traditional classroom instruction. | Meta-Analysis | The study calls for more research into *why* ITS work and how to improve their pedagogical strategies to match human tutors perfectly. | Serves as the foundational theory proving that ITS have a strong positive impact on learning outcomes globally. |
| 3 | Zerkouk, M., Mihoubi, M., & Chikhaoui, B. (2025) | A Comprehensive Review of AI-based Intelligent Tutoring Systems: Applications and Challenges (*Journal of Computers in Education*) | While AI-based ITS are advancing rapidly, they still face challenges in student engagement, emotional recognition, and adapting to diverse learning styles. | Systematic Review | Technical and pedagogical challenges remain; the systems often lack emotional intelligence and can fail to keep students motivated long-term. | Highlights the key limitations and challenges, showing that the "overall effectiveness" is not guaranteed and depends on overcoming current AI limitations. |

### Key Insights for Overall Effectiveness
*   **Improved Learning Outcomes:** The literature confirms that ITS generally have a strong positive effect on student grades compared to traditional settings.
*   **Variability:** Effectiveness varies based on the subject, implementation, and student demographics.
*   **Human-AI Comparison:** ITS are excellent, but they still have slight limitations compared to the best human tutors (especially in emotional support and motivation).

### References
Leite, W. L., Zhang, H., Rana, S., Hao, Y., Busch, A. H., Kong, L., & Kuang, H. (2026). Do Intelligent Tutoring Systems Benefit K-12 Students? A Meta-Analysis and Evaluation of Heterogeneity of Treatment Effects in the U.S. *Journal of Research on Educational Effectiveness*. https://doi.org/10.1080/19345747.2026.2736856

VanLehn, K. (2011). The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems. *Educational Psychologist*, *46*(4), 197-221.

Zerkouk, M., Mihoubi, M., & Chikhaoui, B. (2025). A Comprehensive Review of AI-based Intelligent Tutoring Systems: Applications and Challenges. *Journal of Computers in Education*. https://doi.org/10.48550/arXiv.2507.18882

---



## Group Summary – Common Themes

| Common theme | Papers | What the papers show |
| --- | --- | --- |
| Match support to the student’s needs | Cody et al. (2022), Singh et al. (2013), Haldeman et al. (2018), Mitrovic & Martin (2004), Shareghi Najar et al. (2016), Chrysafiadi et al. (2023) | A tutor can use a student’s skill level, code errors, or need for help to choose a hint, give feedback, or select the next task. |
| Give students a clear next action | Cody et al. (2022), Marwan & Price (2023), Denny et al. (2020) | A hint can show the next step. A short explanation can help students understand the problem and decide what to try. |
| Check task performance and learning | Marwan & Price (2023), Price et al. (2020), Shareghi Najar et al. (2016), Chrysafiadi et al. (2023) | The results vary across studies. A tutor may help students finish a task, so it is also worth checking whether they can solve a new task on their own. | | Overall effectiveness and limitations | Leite et al. (2026), VanLehn (2011), Zerkouk et al. (2025) | ITS are generally effective and close to human tutors, but their success varies by context, and they still face challenges in emotional support and long-term motivation. |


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
