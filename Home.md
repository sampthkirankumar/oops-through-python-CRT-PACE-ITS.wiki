Welcome to the oops-through-python-CRT-PACE-ITS wiki!
class employee():
    def __init__(self, name, age, salary):
        self.name = name
        self.age = age
        self.salary = salary
  class childemployee1(employee):
      def __init__(self,name,age,salary):
          self.name = name
          self.age = age
          self.salary = salary

class childemployee2(childemployee1):
    def __init__(self,name,age,salary):
        self.name = nam
        self.age = age
        self.salary = salary
  emp1 = employee('kiran',20,5000)
  emp2 = childemployee1('phani',19,2000)

  print(emp1.age)
  print(emp2.age)

