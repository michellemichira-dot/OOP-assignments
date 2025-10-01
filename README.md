# -------------------------------
# Assignment 1: Design Your Own Class 🏗️
# -------------------------------

# Base class
class Device:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

    def device_info(self):
        return f"Device: {self.brand} {self.model}"


# Child class (Smartphone inherits from Device)
class Smartphone(Device):
    def __init__(self, brand, model, storage, battery):
        super().__init__(brand, model)  # Call parent constructor
        self.storage = storage
        self.__battery = battery  # Encapsulation: private attribute

    def charge(self, amount):
        if amount > 0:
            self.__battery += amount
            if self.__battery > 100:
                self.__battery = 100
            print(f"🔋 Battery charged. Current battery: {self.__battery}%")

    def use(self, hours):
        self.__battery -= hours * 5
        if self.__battery < 0:
            self.__battery = 0
        print(f"📱 Used for {hours} hours. Battery left: {self.__battery}%")

    def get_battery(self):
        return self.__battery


# -------------------------------
# Activity 2: Polymorphism Challenge 🎭
# -------------------------------

class Car:
    def move(self):
        print("🚗 Driving on the road...")

class Plane:
    def move(self):
        print("✈️ Flying in the sky...")

class Boat:
    def move(self):
        print("🚤 Sailing on the water...")


# -------------------------------
# Main Program Execution
# -------------------------------
if __name__ == "__main__":
    # Assignment 1 Demo
    print("=== Smartphone Demo ===")
    phone1 = Smartphone("Samsung", "Galaxy S24", "256GB", 80)
    print(phone1.device_info())
    phone1.use(3)
    phone1.charge(15)
    print(f"Remaining battery: {phone1.get_battery()}%\n")

    # Activity 2 Demo
    print("=== Polymorphism Demo ===")
    vehicles = [Car(), Plane(), Boat()]
    for v in vehicles:
        v.move()

