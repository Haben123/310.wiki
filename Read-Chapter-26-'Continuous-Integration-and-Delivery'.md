 *What is the difference between between continuous integration and continuous delivery?
Continuous integration is the process of collaborating on a shared code base, merging disparate code changes into a version control system, and automatically creating and testing builds.Continuous delivery is Continuous delivery is the process of automatically deploying builds to non production environments after the continuous integration process completes.
"_Continuous delivery is an approach which incorporates the concepts of continuous integration, automated testing and continuous deployment. The difference between continuous delivery and deployment is that business teams may decide not to release software into production with continuous delivery due to various reasons"_

* What does continuous integration give programmers?  What does continuous delivery allow programmers to do?
Continuous Integration (CI) is a development practice that requires developers to integrate code into a shared repository several times a day. Each check-in is then verified by an automated build, allowing teams to detect problems early.
CDev is when all the changes are made, it gives programmers a chance to test the changes in a non critical environment. Continuous Delivery is to make sure the software is always ready to go to production, even if the team decides not to do it for business reasons.

* What does Automate end-to-end mean in this context?
It means that from when the change or process is identified and place to begin. after that, there is no human communication  taking place. From the start to finish the change occurs automatically. The **first end** is being start, the **last end** is being finish.

* What's the purpose of a dev, stage and prod server?
DEV is used for integrating updates from multiple developers, Stage is used for manual and automated testing and for further vetting of changes and software updates. also, Prod is used for implementing service for real users.
* What is environment parity?
Environment parities happen when unanticipated problems occur from a change or process that should have passed the final phase which is production, change or process can't work in the environment for some reasons that don't make sense.