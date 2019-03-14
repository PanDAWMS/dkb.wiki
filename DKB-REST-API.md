Development guide
---

Branch 'api' is used as a master for the API instance installed on [aiatlas172](http://aiatlas172.cern.ch:5080), so should be treated with care and respect. Main developer of the API server is [Marina Golosova](https://github.com/mgolosova), so she is the one you need in case of any questions.

There are few simple rules to make sure things will go fine:
1. Any changes in 'api' branch should be done via pull requests. *(anyone)*
1. Before any merge try to apply changes on bamboo@KI. *(mgolosova)*
1. After every merge, run `puppet agent -t` command on aiatlas172. *(mgolosova)*
1. In case of failure after the merge, if the reason is not too obvious, revert the merge. *(mgolosova)*
1. *To be ccontinued...*