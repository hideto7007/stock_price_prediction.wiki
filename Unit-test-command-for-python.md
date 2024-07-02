```bash

# execution target test case
coverage run --source=script -m unittest discover


# execution test case
- coverage run -m unittest discover -s tests
- coverage run --source=. -m unittest discover

# output report
- coverage report

# output html
- coverage html
- open htmlcov/index.html
```