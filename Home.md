```
import locale
import datetime

locale.setlocale(locale.LC_ALL, "de-de")
now = datetime.datetime.now()

__author__ = "Julian Scholler"
__version__ = "1.0"


class Automat:
    ticketPrice = None  # Int in Cents!!!
    paidSoFar = None  # Int
    wholeSum = None  # Int

    # Constructor
    def __init__(self, ticketPrice):
        self.ticketPrice = ticketPrice
        self.paidSoFar = 0
        self.wholeSum = 0

        self._money = {1: None, 2: None, 5: None, 10: None, 20: None, 50: None, 100: None, 200: None}
        self._money[1] = 1     * 40  # 40x 1 Cents in the Automat
        self._money[2] = 2     * 30
        self._money[5] = 5     * 28
        self._money[10] = 10   * 25
        self._money[20] = 20   * 24
        self._money[50] = 50   * 21
        self._money[100] = 100 * 18
        self._money[200] = 200 * 16

    def welcomeGreeting(self):
        print("Welcome")
        print(str(now))
        print("Ticketprice: ", self.ticketPrice, "Cents")

    def setTicketPrice(self, ticketPrice):
        self.ticketPrice = ticketPrice

    def returnTicketPrice(self):
        return self.ticketPrice

    def returnPaidSoFar(self):
        return self.paidSoFar

    def payMoney(self, payment):
        if (payment > 0):
            self.paidSoFar += payment
        else:
            print("Payment not recognized")

    def printTicket(self):

        if (self.paidSoFar >= self.ticketPrice):
            ticket = "German CatConvention"

            print("####################\n")
            print("{0:^50}".format(ticket), "\n")
            print("Ticketprice: " % self.ticketPrice, "Cents\n")
            print("####################\n")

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
            print("You get: ", moneyToReturn, "Cents back")
            return moneyToReturn





test = Automat(350)
test.welcomeGreeting()
test.payMoney(500)
test.HowMuchMoneyIsLeft()
test.returnMoney()





```