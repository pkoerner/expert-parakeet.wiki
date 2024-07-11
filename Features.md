# Features

## User / Auth
- [x] Login/Authenticate via GitHub OAuth
  - Mapping of GitHub-Id <-> User-Id
- [ ] Platform/Global-Roles (exact spec is TODO)
  - An administrator can create courses and course iterations ([#33](https://github.com/pkoerner/expert-parakeet/issues/33)) and everything else an administrator for a course iteration can do
  - Normal users can only do things in the course iterations they are a member of according to their role in it

## Course / Course iterations
- [x] Course vs. Course iteration ([#7](https://github.com/pkoerner/expert-parakeet/issues/7))
- [x] Create a new course
- [x] Create a new course iteration
- [x] Membership of user in course iteration
- [ ] Roles for a user within a course iteration (only partially implemented, exact spec is TODO)
  - `student`: can answer question sets for the course iteration
  - `corrector`: can evaluate answered question sets for the course iteration
  - `administrator`: can modify members ([#63](https://github.com/pkoerner/expert-parakeet/issues/63)) and question sets for the course iteration, can create questions and question sets
    - should only be able to modify "own" questions and question sets, but who owns a question? -> the course?
  - [ ] Only the relevant views are available ([#27](https://github.com/pkoerner/expert-parakeet/issues/27))

## Question / Question sets
- Different question types ([#31](https://github.com/pkoerner/expert-parakeet/issues/31))
  - [x] Free Text ([#4](https://github.com/pkoerner/expert-parakeet/issues/4))
  - [x] Single Choice ([#2](https://github.com/pkoerner/expert-parakeet/issues/2))
  - [x] Multiple Choice ([#3](https://github.com/pkoerner/expert-parakeet/issues/3))
  - [ ] Attribution ([#5](https://github.com/pkoerner/expert-parakeet/issues/5))
- [x] Create question ([#100](https://github.com/pkoerner/expert-parakeet/issues/100) [#114](https://github.com/pkoerner/expert-parakeet/issues/114))
- [ ] Create question set ([#99](https://github.com/pkoerner/expert-parakeet/issues/99))

## Answers / Correction
- [x] Answer question
  - route is `/question/:id`, reachable from `/question-set/:id`
  - problems:
    - this does not take into account the question set this question belongs to
    - this does not take into account previous answers for this question
- [x] View question set (route is `/question-set/:id`, reachable from `/user-overview`)
- Student's view ([#10](https://github.com/pkoerner/expert-parakeet/issues/10) [#28](https://github.com/pkoerner/expert-parakeet/issues/28))
  - [x] A student should be able to see the course iterations they are a member of (`/user-overview`)
  - [x] A student should be able to see what question sets they can answer (`/user-overview`)
  - [x] A student should be able to answer questions (`/question/:id`)
  - [ ] A student should be able to see what question sets they answered already (and how)
  - [x] A student should be able to see points/feedback for graded answers (`/correction-overview` and `/user-overview`)
- Corrector's view
  - [x] A corrector should be able to see answers they have already graded (`/correction-overview`)
  - [ ] A corrector should be able to see a list of ungraded answers ([#9](https://github.com/pkoerner/expert-parakeet/issues/9))
  - [ ] A corrector should be able to grade an answer ([#119](https://github.com/pkoerner/expert-parakeet/issues/119), [#133](https://github.com/pkoerner/expert-parakeet/issues/133) adds `/new-correction`)
- [ ] Auto grading ([#6](https://github.com/pkoerner/expert-parakeet/issues/6))
