Random number generation
# 링크
 - https://docs.godotengine.org/en/stable/tutorials/math/random_number_generation.html
# 설명
 - 많은 게임이 핵심 게임 매커니즘을 구현하기 위해 무작위성에 의존합니다. 이 페이지는 일반적인 유형의 무작위성과 이를 godot에서 구현하는 방법을 안내합니다. 
 - 난수(random number)를 생성하는 유용한 함수에 대한 간략한 개요을 제공한후 array, dictionary에서 랜덤요소를 가져오는 방법과 GDScript 에서 noise generator를 사용하는 방법을 배웁니다. 
 - 참고 : 컴퓨터는 진정한 난수를 생성할 수 없습니다. 대신 읜사 난수 생성기(pseudo random number generator)에 의존합니다. 

# Global scoepe versus RandomNumberGenerator class
 - godot는 난수를 생성하는 두 가지 방법을 제공합니다. 전역 범위 메서드를 통하거나, RandomNumberGenerator 클래스를 사용하는 것입니다. (https://docs.godotengine.org/en/stable/classes/class_randomnumbergenerator.html#class-randomnumbergenerator)
 - RandomNumberGenerator 를 사용하려면 더 많은 코드가 필요하지만 randi_range() 및 randfn()과 같은 전역범위에서는 찾을 수 없는 많은 메서드를 노출합니다. 
   또한 각각 고유한 시드를 가진 여러 인스턴스를 생성할 수 있습니다. 
 - 이 튜토리얼에서는 메서드가 RandomNumberGenerator 클래스에만 있는 경우를 제외하고 전역범위 메서드를 사용합니다. 

# randomize() 메서드
 - 전역 범위에서 randomize() 메서드를 찾을 수 있습니다. 이 메서드는 프로젝트에서 랜덤시드 초기화를 할 때 딱 한 번만 호출해야 합니다. 여러 번 호출하는 것은 불필요하며 성능에 부정적인 영향을 미칠 수 있습니다. 
 - 메인 씬 스크립트의 _ready() 메서드에 넣는 것이 좋습니다. 
   ~~~
   func _ready():
       randomize()
   ~~~
 - 위 대신 seed() 메서드를 사용해서 랜덤시드를 설정할 수도 있습니다. 이렇게 하면 여러 실행에서 결정적(deterministic) 결과를 얻을 수 있습니다. 
   ~~~
   func _ready():
       seed(12345)
       # 문자열을 시드로 사용하려면, 문자열을 숫자로 해시해야 합니다. To use a string as a seed, you can hash it to a number.
       seed("Hello world".hash())
   ~~~
 - RandomNumberGenerator 클래스를 사용할때에는, 자체 시드를 가져야 하기 때문에 인스턴스에서 randomize() 메서드를 호출해야 합니다. 
   ~~~
   var random = RandomNumberGenerator.new()
   random.randomize()
   ~~~

# Getting a random number
 - godot 에서 난수를 생성하기 위해 가장 일반적으로 사용되는 함수와 방법을 살펴보겠습니다. 
 - randi() 함수는 0~ 2^32-1 사이의 난수를 반환합니다. 최대값이 나머지 연산자(%)를 사용하여 결과를 0과 분모 사이로 제한할 수 있습니다. 
   ~~~
   # Prints a random integer between 0 and 49.
   print(randi() % 50)

   # Prints a random integer between 10 and 60.
   print(randi() % 51 + 10)
   ~~~
 - randf() 함수는 0과 1사이의 임의의 부동소수점 숫자를 반환합니다. 이것은 무엇보다도 가중치된 랜덤확률 시스템(아래나오는 Weighted random probability)을 구현하는데 유용합니다. 
 - randfn()은 정규분포(normal distribution)를 따르는 랜덤 부동소수점 숫자를 반환합니다. 이는 반환된 값이 편차(기본값 1.0)에 따라 달라지는 평균(기본값 0.0)근처에 있을 가능성이 더 높다는 것을 의미합니다. 
   ~~~
   # 평균이 0.0 이고 편차가 1.0인 정규분포에서 랜덤 부동소수점 숫자를 인쇄합니다. Prints a random floating-point number from a normal distribution with a mean 0.0 and deviation 1.0.
   var random = RandomNumberGenerator.new()
   random.randomize()
   print(random.randfn())
   ~~~
 - rand_range() 함수는 from 과 to 사이의 두개의 파라미터를 가지고, from과 to 사이의 랜덤 부동소수점 숫자를 반환합니다. 
   ~~~
   # Prints a random floating-point number between -4 and 6.5.
   print(rand_range(-4, 6.5))
   ~~~
 - RandomNumberGenerator.randi_range() 함수는 from과 to 사이의 두 개의 파라미터를 가지고, from과 to 사이의 임의의 정수를 반환합니다. 
   ~~~
   # Prints a random integer between -10 and 10.
   var random = RandomNumberGenerator.new()
   random.randomize()
   print(random.randi_range(-10, 10))
   ~~~
# Get a random array element
 - 랜덤 정수 생성을 사용하여 배열에서 임의의 요소를 가져올 수 있습니다. 
    ~~~
    var _fruits = ["apple", "orange", "pear", "banana"]

      func _ready():
          randomize()

          for i in range(100):
              # 100개의 과일을 랜덤선택 Pick 100 fruits randomly.
              print(get_fruit())


      func get_fruit():
          var random_fruit = _fruits[randi() % _fruits.size()]
          # Returns "apple", "orange", "pear", or "banana" every time the code runs.
          # We may get the same fruit multiple times in a row.
          return random_fruit
    ~~~
 - 동일한 과일이 연속으로 두 번 이상 선택되는 것을 방지하기 위해 이 메서드에 더 많은 로직을 추가할 수 있습니다. 
   ~~~
   var _fruits = ["apple", "orange", "pear", "banana"]
   var _last_fruit = ""


   func _ready():
       randomize()

       # Pick 100 fruits randomly.
       for i in range(100):
           print(get_fruit())


   func get_fruit():
       var random_fruit = _fruits[randi() % _fruits.size()]
       while random_fruit == _last_fruit:
           # The last fruit was picked, try again until we get a different fruit.
           random_fruit = _fruits[randi() % _fruits.size()]

       # 참고 : 선택할 임의의 요소가  array나 dictionary와 같은 참조로 전달되는 경우 대신 _last_fruint = random_fruit.dupliate()를 사용하세요
	   # Note: if the random element to pick is passed by reference,
       # such as an array or dictionary,
       # use `_last_fruit = random_fruit.duplicate()` instead.
       _last_fruit = random_fruit

       # Returns "apple", "orange", "pear", or "banana" every time the code runs.
       # The function will never return the same fruit more than once in a row.
       return random_fruit
   ~~~
 - 이 접근방식은 난수 생성이 덜 반복적으로 느껴지게 합니다. 그러나 제한된 값 집합 사이에서 결과가 핑퐁되는 것을 방지하지는 않습니다. 이를 방지하려면 셔플백 패턴을 대신 사용하세요

# Get a random dictionary value
 - array와 유사한 로직을 dictionary에도 적용할 수 있습니다. 
   ~~~
   var metals = {
       "copper": {"quantity": 50, "price": 50},
       "silver": {"quantity": 20, "price": 150},
       "gold": {"quantity": 3, "price": 500},
   }


   func _ready():
       randomize()

       for i in range(20):
           print(get_metal())


   func get_metal():
       var random_metal = metals.values()[randi() % metals.size()]
       # Returns a random metal value dictionary every time the code runs.
       # The same metal may be selected multiple times in succession.
       return random_metal
   ~~~
   
# Weighted random probability (가중치된 랜덤 확률)
 - randf() 메서드는 0.0과 1.0 사이의 부동소수점 숫자를 반환합니다. 이를 사용하여 다른 결과가 다른 가능성을 갖는 "가중" 확률을 만들 수 있습니다. 
   ~~~
   func _ready():
       randomize()

       for i in range(100):
           print(get_item_rarity())


   func get_item_rarity():
       var random_float = randf()

       if random_float < 0.8:
           # 80% chance of being returned.
           return "Common"
       elif random_float < 0.95:
           # 15% chance of being returned.
           return "Uncommon"
       else:
           # 5% chance of being returned.
           return "Rare"
   ~~~

# "Better" randomness using shuffle bags
 - 위와 같은 예를 들어 랜덤으로 과일을 따고 싶습니다. 그러나 과일을 선택할 때마다 난수 생성에 의존하면 정규분포에 덜 균일해질 수 있습니다. 
   플레이어가 운이 좋으면(또는 나쁘면) 같은 과일을 세 번 이상 연속으로 얻을 수도 있습니다. 
 - shuffle bag (셔플백) 패턴을 사용하여 이를 수행할 수 있습니다. 선택한 후 배열에서 요소를 제거하여 작동합니다. 여러 항목을 선택한 후에는 배열이 비어 있게 됩니다. 이 경우 기본값으로 다시 초기화합니다. 
   ~~~
   var _fruits = ["apple", "orange", "pear", "banana"]
   # 원래의 값인 "fruits"로 복원할수 있도록 하는 과일배열의 복사본입니다.  A copy of the fruits array so we can restore the original value into `fruits`.
   var _fruits_full = []


   func _ready():
       randomize()
       _fruits_full = _fruits.duplicate()
       _fruits.shuffle()

       for i in 100:
           print(get_fruit())


   func get_fruit():
       if _fruits.empty():
           # Fill the fruits array again and shuffle it.
           _fruits = _fruits_full.duplicate()
           _fruits.shuffle()

       # Get a random fruit, since we shuffled the array,
       # and remove it from the `_fruits` array.
       var random_fruit = _fruits.pop_front()
       # Prints "apple", "orange", "pear", or "banana" every time the code runs.
       return random_fruit
   ~~~
 - 위의 코드를 실행할 때, 같은 과일을 두 번 연속으로 얻을 수 있는 기회가 있다. 일단 과일을 선택하면 배열이 비어 있지 않으면 더 이상 가능한 반환 값이 되지 않습니다. 
   배열이 비어 있으면 다시 기본값으로 재설정하여 동일한 결과를 한 번만 얻을 수 있습니다.
 
# Random noise
 - 위의 난수 생성은 입력에 따라 천천히 변하는 값이 필요할 때 한계를 보일 수 있습니다. 입력은 위치, 시간, 또는 다른 항목이 될 수 있습니다. 
 - 이를 달성하기 위해, noise 함수를 사용할 수 있습니다. 노이즈 함수는 사실적으로 보이는 지형을 생성하기 위한 절차적 생성에서 특히 많이 사용됩니다. 
   이를 위해 godot는 1D, 2D, 3D, 4D 노이즈를 지원하는 OpenSimplexNoise를 제공합니다. 다음은 1D 노이즈의 예입니다. 
   ~~~
   var _noise = OpenSimplexNoise.new()

   func _ready():
       randomize()
       # Configure the OpenSimplexNoise instance.
       _noise.seed = randi()
       _noise.octaves = 4
       _noise.period = 20.0
       _noise.persistence = 0.8

       for i in 100:
           # Prints a slowly-changing series of floating-point numbers
           # between -1.0 and 1.0.
           print(_noise.get_noise_1d(i))
   ~~~