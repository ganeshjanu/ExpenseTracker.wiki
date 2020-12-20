# JPMorgan Chase Bank
-------------------

Round - 1
----------

Convert Binary to Integer
--------------------------

101 = 5

111 = 7

1001 = 9

public long convertBinaryToNumber(String binaryText) {

if(binaryText == null || binaryText.trim().length == 0 ) {

return 0;

}

int counter = 1;

char[] binaryChars= binaryText.getChars();

int length = binaryText.size();

long total = Integer.parseInt(binaryChars[length -1]);

for(int idx = length - 2; idx >= 0; idx --) {

	int currentNo = Integer.parseInt(binaryChars[idx]));

	counter = counter * 2;

	if(currentNo != 0) {	
	
		total =  counter + total;
		
	}

}

}

Write Sample jUnit Test case method
--------------------------------------

testNull()

testEmpty()

testNonInteger()

testInteger()


Round - 2
-----------

