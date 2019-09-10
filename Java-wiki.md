# Array copy and assignment
Copying and assigning an array to another are two different things and has consequences of values and memory allocation.
array_a = array_b will point to same memory location.
Use following copy methods:
 
import java.util.Arrays 

1. Object.clone()
2. Arrays.copyOf()
3. Arrays.copyOfRange()
4. System.arraycopy()
   
   arraycopy(Object src, int srcPos, Object dest, int destPos, int length)
