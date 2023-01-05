# Python3 program to validate Visa
# Card number using regular expression
import re
 
# Function to validate Visa Card
# number using regular expression.
def isValidmasterCardNo(string):
    z = "valid master card"
    # Regex to check valid master card
    # Card number
    regex = "^(?:5[1-5][0-9]{2}|222[1-9]|22[3-9][0-9]|2[3-6][0-9]{2}|27[01][0-9]|2720)[0-9]{12}$";
 
    # Compile the ReGex
    p = re.compile(regex);
     
    # If the string is empty
    # return false
    if (string == ''):
        return False;
         
    # Pattern class contains matcher()
    # method to find matching between
    # given string and regular expression.
    m = re.match(p, string);
     
    # Return True if the string
    # matched the ReGex else False
    if m is None:
        return False
    else:
        print(z) 
 
# Driver code
if __name__ == "__main__":

    # Test Case 1
    str1 = "4155279860457";
    print(isValidmasterCardNo(str1));
     
    # Test Case 2
    str2 = "4155279860457201";
    print(isValidmasterCardNo(str2));
     
    # Test Case 3
    str3 = "5114496353984312";
    print(isValidmasterCardNo(str3));
     
    # Test Case 4
    str4 = "6155279860457";
    print(isValidmasterCardNo(str4));
     
    # Test Case 5
    str5 = "415a27##60457";
    print(isValidmasterCardNo(str5));

def isValidexpressCardNo(string):
    u = "valid american express"
    # Regex to check valid express
    # Card number
    regex = "^3[47][0-9]{13}$";
 
    # Compile the ReGex
    p = re.compile(regex);
     
    # If the string is empty
    # return false
    if (string == ''):
        return False;
         
    # Pattern class contains matcher()
    # method to find matching between
    # given string and regular expression.
    m = re.match(p, string);
     
    # Return True if the string
    # matched the ReGex else False
    if m is None:
        return False
    else:
        print(u)
 
# Driver code
if __name__ == "__main__":
     
    # Test Case 1
    str1 = "4155279860457";
    print(isValidexpressCardNo(str1));
     
    # Test Case 2
    str2 = "4155279860457201";
    print(isValidexpressCardNo(str2));
     
    # Test Case 3
    str3 = "378282246310005";
    print(isValidexpressCardNo(str3));
     
    # Test Case 4
    str4 = "6155279860457";
    print(isValidexpressCardNo(str4));
     
    # Test Case 5
    str5 = "415a27##60457";
    print(isValidexpressCardNo(str5));

def isValiddinerCardNo(string):
    c = "valid diners club"
    # Regex to check valid diners club
    # Card number
    regex = "^^3(?:0[0-5]|[68][0-9])[0-9]{11}$";
 
    # Compile the ReGex
    p = re.compile(regex);
     
    # If the string is empty
    # return false
    if (string == ''):
        return False;
         
    # Pattern class contains matcher()
    # method to find matching between
    # given string and regular expression.
    m = re.match(p, string);
     
    # Return True if the string
    # matched the ReGex else False
    if m is None:
        return False
    else:
        print(c)
 
# Driver code
if __name__ == "__main__":
     
    # Test Case 1
    str1 = "4155279860457";
    print(isValiddinerCardNo(str1));
     
    # Test Case 2
    str2 = "4155279860457201";
    print(isValiddinerCardNo(str2));
     
    # Test Case 3
    str3 = "30569309025904";
    print(isValiddinerCardNo(str3));
     
    # Test Case 4
    str4 = "6155279860457";
    print(isValiddinerCardNo(str4));
     
    # Test Case 5
    str5 = "415a27##60457";
    print(isValiddinerCardNo(str5));

def isValiddiscoverCardNo(string):
    y = "valid discover"
    # Regex to check valid discover
    # Card number
    regex = "^6(?:011|5[0-9]{2})[0-9]{12}$";
 
    # Compile the ReGex
    p = re.compile(regex);
     
    # If the string is empty
    # return false
    if (string == ''):
        return False;
         
    # Pattern class contains matcher()
    # method to find matching between
    # given string and regular expression.
    m = re.match(p, string);
     
    # Return True if the string
    # matched the ReGex else False
    if m is None:
        return False
    else:
        print(y)
 
# Driver code
if __name__ == "__main__":
     
    # Test Case 1
    str1 = "4155279860457";
    print(isValiddiscoverCardNo(str1));
     
    # Test Case 2
    str2 = "4155279860457201";
    print(isValiddiscoverCardNo(str2));
     
    # Test Case 3
    str3 = "6011111111111117";
    print(isValiddiscoverCardNo(str3));
     
    # Test Case 4
    str4 = "6155279860457";
    print(isValiddiscoverCardNo(str4));
     
    # Test Case 5
    str5 = "415a27##60457";
    print(isValiddiscoverCardNo(str5));

def isValidjcbCardNo(string):
    x = "valid JCB" 
    # Regex to check valid jcb
    # Card number
    regex = "^(?:2131|1800|35\d{3})\d{11}$";
 
    # Compile the ReGex
    p = re.compile(regex);
     
    # If the string is empty
    # return false
    if (string == ''):
        return False;
         
    # Pattern class contains matcher()
    # method to find matching between
    # given string and regular expression.
    m = re.match(p, string);
     
    # Return True if the string
    # matched the ReGex else False
    if m is None:
        return False
    else:
        print(x)
 
# Driver code
if __name__ == "__main__":
     
    # Test Case 1
    str1 = "4155279860457";
    print(isValidjcbCardNo(str1));
     
    # Test Case 2
    str2 = "4155279860457201";
    print(isValidjcbCardNo(str2));
     
    # Test Case 3
    str3 = "3530111333300000";
    print(isValidjcbCardNo(str3));
     
    # Test Case 4
    str4 = "6155279860457";
    print(isValidjcbCardNo(str4));
     
    # Test Case 5
    str5 = "415a27##60457";
    print(isValidjcbCardNo(str5));

def isValidVisaCardNo(string):
    t = "valid visa"
    # Regex to check valid Visa
    # Card number
    regex = "^4[0-9]{12}(?:[0-9]{3})?$";
 
    # Compile the ReGex
    p = re.compile(regex);
     
    # If the string is empty
    # return false
    if (string == ''):
        return False;
         
    # Pattern class contains matcher()
    # method to find matching between
    # given string and regular expression.
    m = re.match(p, string);
     
    # Return True if the string
    # matched the ReGex else False
    if m is None:
        return False
    else:
        print(t)
 
# Driver code
if __name__ == "__main__":
     
    # Test Case 1
    str1 = "4155279860457";
    print(isValidVisaCardNo(str1));
     
    # Test Case 2
    str2 = "4155279860457201";
    print(isValidVisaCardNo(str2));
     
    # Test Case 3
    str3 = "4155279";
    print(isValidVisaCardNo(str3));
     
    # Test Case 4
    str4 = "6155279860457";
    print(isValidVisaCardNo(str4));
     
    # Test Case 5
    str5 = "415a27##60457";
    print(isValidVisaCardNo(str5));