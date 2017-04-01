#### 例如：
```
a， b
c
d， f
````
输出为：
```
acd
bcd
acf
bcf
```

#### java实现：
```
package com.test.general;

import java.util.ArrayList;
import java.util.List;

public class AllCharCombination {

	public static void main(String args[]) {
		List<char[]> list = new ArrayList<>();
		list.add(new char[] { 'a', 'b', 'e' });
		list.add(new char[] { 'c' });
		list.add(new char[] { 'd', 'f' });
		// list.add(new char[]{'g', 'h'});
		method("", list);
	}

	public static void method(String now, List<char[]> list) {
		if (list == null || list.size() == 0) {
			System.out.println(now);
			return;
		} else {
			// 复制一个副本
			List<char[]> copy = copyList(list);
			char[] charArr = copy.get(0);
			copy.remove(0);
			for (int i = 0; i < charArr.length; i++) {
				method(now + charArr[i], copy);
			}
		}
	}

	public static List<char[]> copyList(List<char[]> list) {
		List<char[]> result = new ArrayList<>();
		for (int i = 0; i < list.size(); i++) {
			result.add(list.get(i));
		}
		return result;
	}
}

```
