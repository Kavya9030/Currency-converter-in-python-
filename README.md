# Currency-converter-in-python-
Currency Converter is a Python program that converts an amount from one currency to another using predefined exchange rates. It supports multiple currencies and provides a simple command-line interface for users.



CODE:-
# Currency Converter in Python

def currency_converter():
    print("===================================")
    print("       CURRENCY CONVERTER")
    print("===================================")

    # Exchange rates based on 1 USD
    rates = {
        "USD": 1.0,
        "INR": 95.0,
        "EUR": 0.86,
        "GBP": 0.75,
        "JPY": 147.0,
        "AUD": 1.52
    }

    print("\nAvailable currencies:")
    print("USD - US Dollar")
    print("INR - Indian Rupee")
    print("EUR - Euro")
    print("GBP - British Pound")
    print("JPY - Japanese Yen")
    print("AUD - Australian Dollar")

    from_currency = input("\nEnter source currency: ").upper()
    to_currency = input("Enter target currency: ").upper()

    if from_currency not in rates or to_currency not in rates:
        print("Invalid currency code!")
        return

    try:
        amount = float(input("Enter amount: "))

        if amount < 0:
            print("Amount cannot be negative.")
            return

        # Convert source currency to USD, then USD to target currency
        usd_amount = amount / rates[from_currency]
        converted_amount = usd_amount * rates[to_currency]

        print("\n-----------------------------------")
        print(f"{amount:.2f} {from_currency} = "
              f"{converted_amount:.2f} {to_currency}")
        print("-----------------------------------")

    except ValueError:
        print("Please enter a valid number.")


currency_converter()



SAMPLE INPUT:-
Enter source currency: USD
Enter target currency: INR
Enter amount: 100



SAMPLE OUTPUT :-
100.00 USD = 9500.00 INR


FEATURES :-
*Convert between multiple currencies
*Supports USD, INR, EUR, GBP, JPY and AUD
*Easy-to-use command-line interface
*Supports decimal amounts
*Validates currency codes
