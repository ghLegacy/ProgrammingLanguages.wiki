# Array copy and assignment
Copying and assigning an array to another are two different things and has consequences of values and memory allocation.
array_a = array_b will point to same memory location.
use copy methods such as System.arraycopy, Arrays.copyOf or array_a.clone() etc.