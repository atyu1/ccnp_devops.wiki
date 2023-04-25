# CI/CD
- Continous Integration - regularly build and test the code
- Continous Delivery - Wait for manual deployment
- Continuous Deployment - Automatic production deployment

# Continous Integration
- Integrate Code into feature branch frequently 
- Regularly check the code and provide feedback
- `Fail fast`
- Benefits: Ensure less bug, cheaper debug, cheap and fast testing, better code quality, less revisit of the code

## Stages of CI
- Build - prepare the code for UAT - user acceptance test
  - Integration - helps to merge code into single code base
  - Test - Linting and Unit Testing
  - Final Build

### Linting
- Check for syntax issues, following norms, style issues
- Avoid imports which are not used
- Can be built to IDE too

- Python linters:
1. Pylint - style-check linters - very complete
1. Pyflakes - syntax checker for source files - no style check
1. Bandit - security analysis tool - checking passwords, unsafe modules, it is static analyser and not running it
1. Pycodestyle - style-check - check against PEP8
1. Pydocstyle - documentation checker - analyze if anything is not documented
1. Black - use pycodestyle and formating the code 

### Unit Testing
- Check and verify that code behaves as expected
- Testing small parts of the code

### Final Build
- Merge into the feature branch
- Peer review may be needed
- Create and artifact automatically