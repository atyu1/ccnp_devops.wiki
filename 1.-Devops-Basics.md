# Intro
Developers and Operations are in silos due to:
- Developers like to: Release New Applications/Features or add them
- Operations like: stable environment and application with easy operation

Success and Goals are differently measured for both teams.
Operations must deploy and delay new releases due to MW and change schedule.

# Agile
- Helps to ensure that more stable code is created and ensure stability
- It is done by more frequent release and testing cycles

# DevOps
- Tries to bring operations and coders more closer together to understand each problem
- Focus on CALMS Model:
1. Culture - Agile and Lean - Business Focused - Trust, Support, Collaboration, No victims or blame, Failures are for learning
2. Automation - Automate everything - Improved speed and frequency (testing, deployment,...) - reducing manual effort
3. Lean - Reduce waste - eliminate all what does not add value- focus on people - optimize
4. Measurement - Implemenet monitoring and observability - Measure everything - Try to visuialize for better understanding
5. Sharing - Share goals, responsibilities, ideas, code - Improve collaboration - use github or gitlab

# CI/CD - Continuous Integration/Continuous Delivery
- Traditional model was waterfall
- Agile breaks to smaller cicles
- CI/CD create even smaller parts where all are tested
- After testing, code can be merged and be ready for release/sub releases
- At the end we provide report about results and the best is to notify automatically when its done

# IaC - Infrastructure as a Code
- Infrastrucute can be create from template or code
- It makes it easier to recreate and create consistent environments for testing and production
- Save to github so benefit from versioning and history of changes
