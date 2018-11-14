Kilda consists of next testing layers:
- unit tests
- [ATDD](/telstra/open-kilda/tree/develop/services/src/atdd) tests (deprecated)
- [Functional tests](/telstra/open-kilda/tree/develop/services/src/functional-tests)
- [ATDD-staging](/telstra/open-kilda/tree/develop/services/src/atdd-staging)

Each module has a comprehensive README file, describing the purpose, how to run, etc.  
Currently we actively develop 'unit tests' and 'functional tests' modules. ATDD is being deprecated and replaced with functional tests. ATDD-staging contains high-level cucumber scenarios which we run as smoke set and rarely update.
***

## Coverage
It's really difficult to assess the coverage rate. We compiled a [list](https://docs.google.com/spreadsheets/d/1lKe2t-Dc27htKuYx6LiikdKSomRYNyUKyK4mk1lmaEA/edit?usp=sharing) of high-level test-cases, marked which ones are covered by automation and compiled a percentage 'rate' of how much is covered. But one should understand that provided numbers is a rough estimate.

## Defects
Defects are logged to the backlog and assigned to the 'Open Kilda Board' project. Each defect should also have label 'Bug' and one of the 'priority' labels. As usual, defect should have steps to reproduce, expected and actual result.  
If possible, it is preferable to attach a functional-test that reproduces the issue.
