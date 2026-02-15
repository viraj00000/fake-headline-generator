# fake-headline-generatorthis 
#import the random module

import random

# create subject

subjects=[
    "shahrukh khan",
    "ms dhoni",
    "virat kohli",
    "a mumbai cat",
    "a group of monkeys",
    "prime minister modi",
    "auto rickshaw driver from delhi"
]

actions=[
    "launches",
    "cancels",
    "dances with",
    "eats",
    "declares war on",
    "orders",
    "celebrates"
]

places_or_things=[
    "at red fort",
    "in pune local train",
    "a plate of samosa",
    "inside parliament",
    "at ganga ghat",
    "during IPL match",
    "at India Gate"
]


# 3 start the headline generation loop

while True:
    subjects=random.choice (subjects)
    actions =random.choice(actions)
    places_or_things= random.choice(places_or_things)

    headline =f"BREAKING NEWS: {subjects} {actions} {places_or_things}"
    print("\n"+headline)


    user_input = input("\nDo you want another headline? (yes/no): ").strip().lower()
    if user_input == "no":
        break
#print goodby message  
print("\nThank you for using the fake news headline generator. Have a fun day!")
