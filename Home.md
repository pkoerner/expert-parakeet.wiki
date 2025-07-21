Welcome to the expert-parakeet wiki!

# Styleguide & Good practices

* Standard language for naming and documentation is english
* Every implemented function should include a docstring
* Branches should follow the the [Conventional Branch](https://conventional-branch.github.io/) guidlines
    * e.g. `feature/74-add-login-page`
* Commits should follow the the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) guidlines
    * e.g. `fix(login): password field was not masked`
* Implemented functionalities should be tested
* The code should adhere to the format dictated by the [cljstyle](https://github.com/greglook/cljstyle)
    * You can check if your code is compliant with the `clj -A:clj-format check` command
    * You can fix your formatting by running `clj -A:format`


Remember to never change any (significant) state with a GET or HEAD request, see [here](https://github.com/ring-clojure/ring-anti-forgery).
