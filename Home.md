```
import locale
import datetime

locale.setlocale(locale.LC_ALL, "de-de")
now = datetime.datetime.now()



author = __author__ = "Julian Scholler"
version = __version__ = "1.0"


class Automat:
    ticketPrice = None  # Int in Cents!!!
    paidSoFar   = None  # Int
    wholeSum    = None  # Int
    payment     = None


    # Constructor
    def __init__(self, ticketPrice):
        self.ticketPrice = ticketPrice
        self.paidSoFar = 0
        self.wholeSum = 0
        self.payment = 0




        self._money = {1: None, 2: None, 5: None, 10: None, 20: None, 50: None, 100: None, 200: None}
        self._money[1]   = 1    * 40  # 40x 1 Cents in the Automat
        self._money[2]   = 2    * 30
        self._money[5]   = 5    * 28
        self._money[10]  = 10   * 25
        self._money[20]  = 20   * 24
        self._money[50]  = 50   * 21
        self._money[100] = 100  * 18
        self._money[200] = 200  * 16

    def welcomeGreeting(self):
        print("Welcome to the not fully functional automat made by", author)
        print("Its currently running on version: ", __version__)
        print("Date",now)
        print("Ticketprice: ", self.ticketPrice, "Cents\n")

    def setTicketPrice(self, ticketPrice):
        self.ticketPrice = ticketPrice

    def returnTicketPrice(self):
        return self.ticketPrice

    def returnPaidSoFar(self):
        return self.paidSoFar

    def payMoney(self):
        self.payment = int(input("Put money in to start the process:\n "))
        if (self.payment > 0):
            self.paidSoFar += self.payment
        else:
            print("Payment not recognized")

    def printTicket(self):

        if (self.paidSoFar >= self.ticketPrice):
            ticket = "German CatConvention"

            print("#######################")
            print("{0:^0}".format(ticket))
            print("Ticketprice: ", self.ticketPrice, "Cents")
            print("#######################\n")

    def cashBack(self):

        if (self.paidSoFar > self.ticketPrice):
            cashback = self.paidSoFar - self.ticketPrice
            return cashback

    def HowMuchMoneyIsLeft(self):

        try:
            inputCoinsLeft = int(input("Enter curreny you wanna check how much is left: "))
            cointAmountLeft = int(self._money[inputCoinsLeft] / inputCoinsLeft)
            print(self._money[inputCoinsLeft], "Cents")
            print("There is :", inputCoinsLeft, "Cent *", cointAmountLeft, "times left in the automat")
        except:
            ValueError
            print(ValueError)

    def returnMoney(self):
        if(self.paidSoFar > self.ticketPrice):
            moneyToReturn = self.paidSoFar - self.ticketPrice
            print("You paid: ", self.paidSoFar, "Cents and the ticket costs: ", self.ticketPrice, "Cents\n")
            print("So you get: ", moneyToReturn, "Cents back\n")
            return moneyToReturn





test = Automat(350)
test.welcomeGreeting()
test.payMoney()
test.returnMoney()
test.printTicket()
test.HowMuchMoneyIsLeft()






```