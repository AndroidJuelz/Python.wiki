```import locale
import datetime



locale.setlocale(locale.LC_ALL, "de-de")
now = datetime.datetime.now()


__author__ = "Julian Scholler"
__version__ = "1.0"


class Automat:

      ticketPrice = None #Int in Cents!!!
      paidSoFar   = None #Int
      wholeSum    = None #Int

      #Constructor
      def __init__(self, ticketPrice):
          self.ticketPrice = ticketPrice
          self.paidSoFar   = 0
          self.wholeSum    = 0


      def welcomeGreeting(self):
          print("Welcome")
          print(str(now))



      def _set_ticketPrice(self, ticketPrice):
          self.ticketPrice = ticketPrice


      def _return_ticketPrice(self, ticketPrice):
          return ticketPrice


      def _return_paidSoFar(self):
          return self.paidSoFar


      def _pay_Money(self, payment):
          if(self.payment > 0):
              self.paidSoFar += payment
          else:
              print("Payment not recognized")


      def _print_Ticket(self):

        if(self.paidSoFar >= self.ticketPrice):
            ticket = "German CatConvention"

            print("####################\n")
            print("{0:^50}".format(ticket), "\n")
            print("Ticketprice: " %self.ticketPrice, "Cents\n")
            print("####################\n")


      def _check_For_Money_Left(self, ticketPrice):
            self.ticketPrice = ticketPrice
            #key-values the first one equals money in cent
            money = {1 : 40, 2 : 30, 5 : 28, 10 : 25, 20 : 24, 50 : 21, 100 : 18, 200 : 16}



test = Automat(250)
test.welcomeGreeting()









```