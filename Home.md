## Proposed use cases

### Simple
```python
from thirtythreecows import render_template
template = "У Васи было {x} яблок, а у Коли {y} груш.\
Всего у них было {z} фруктов"
render_template(template, {'x':1, 'y': 2, 'z': 3})
# "У Васи было 1 яблоко, а у Коли 2 груши. Всего у них было 3 фрукта"
render_template(template, {'x':10, 'y': 20, 'z': 30})
# "У Васи было 10 яблок, а у Коли 20 груш. Всего у них было 30 фруктов"
```