<h1>Statement of Originality</h1>

I Jiaxi Shen declare that everything I have submitted in this assignment is entirely my own work, with exceptions given below.



<h2>Inspiration</h2>

1.   Calculate.transform(). reference from: https://blog.csdn.net/qq_39456707/article/details/82690892

2.   MainActivity.OnClick().case R.id.button10 && case R.id.button32. reference from:
     https://blog.csdn.net/andanwubian/article/details/81974194



<h2>Code</h2>

1.   public static List<String> transform(String notation){
        List<String> element = new ArrayList<>();
        Stack<String> stack = new Stack<>();

        //simplify the notation by replace "__" by "_"
        for (int i = 0;i<notation.trim().length();i++){
            if (notation.charAt(i) == '_'&&i!=notation.length()-1){
                if (notation.charAt(i+1)=='_'){
                    int l = notation.length();
                    notation = notation.substring(0,i+1)+notation.substring(i+2,l);
                    if (i!=0){
                        i--;
                    }
                }
            }
        }

        //replace all special function such as sin by its calculate result.
        String[] strings = fixNotation(notation);

        //change the infix notation form into postfix notation form
        //use stack to get the order and ensure the ")" must meet the closest "("
        for (int i = 0; i < strings.length; i++) {
            String s = strings[i].trim();
            if (isNumber(s)) {
                element.add(s);
            } else if (!s.isEmpty()) {
                if (s.charAt(0) == ')') {
                    while (stack.peek().charAt(0) != '(') {
                        element.add(stack.pop());
                    }
                    stack.pop();
                } else {
                    if (!stack.isEmpty() && !isMaxExp(s.charAt(0), stack.peek().charAt(0))) {
                        while (!stack.isEmpty() && !isMaxExp(s.charAt(0), stack.peek().charAt(0))) {
                            element.add(stack.pop());
                        }
                        stack.push(s);
                    } else {
                        stack.push(s);
                    }
                }
            }
        }
        while (!stack.isEmpty()) {
            element.add(stack.pop());
        }
        return element;
    }

2.  {
                if (input.indexOf(" ") == input.length() - 3) {
                    input = input.substring(0, input.length() - 2);
                }
                if (input.length() > 0) {
                    input = input.substring(0, input.length() - 1);
                }
                inputview.setText(input);
            }


<h1>Statement of Originality</h1>
I Bojie Jia declare that everything I have submitted in this assignment is entirely my own work, with exceptions given below.

<h2>Inspiration </h2>

MainActivity.Onclick case R.id.Button65. reference from //reference: https://blog.csdn.net/rikkatheworld/article/details/77119625

<h3>Code</h3>

case R.id.button65:// first judge it is null or not, than delete
                
            {
                if (input.indexOf(" ") == input.length() - 3) {
                    input = input.substring(0, input.length() - 2);
                }
                if (input.length() > 0) {
                    input = input.substring(0, input.length() - 1);
                }
                inputview.setText(input);
            }
            break;