---
title: C++ STL 关联式容器：map、set 与红黑树原理
date: 2026-07-30 10:00:00
categories:
  - C++
tags:
  - C++
  - STL
  - map
  - set
  - AVL树
  - 红黑树
order: 17
---

# 1. 关联式容器

**序列式容器：string vecotr list stack queue arrary **

**关联是容器：里面存放的是<key, value>**

# 2. 键值对

```c++
#include <iostream>
#include <string>
using namespace std;

int main()
{
	pair<int, string> p(1, "one"); // 结构体
	cout << p.first << " " << p.second << endl;

	auto p2 = make_pair(2, "two"); // 模板函数
	cout << p2.first << " " << p2.second << endl;

}
```

# 3. 树形结构的关联式容器

## 3.1 set

```c++
#include <iostream>
#include <set>
using namespace std;

int main()
{
	set<int> s;
	s.insert(2);
	s.insert(3);
	s.insert(6);
	s.insert(6);
	s.insert(6);

// 1.迭代器遍历
	set<int>::iterator it1 = s.begin();
	while (it1 != s.end())
	{
		cout << *it1 << " ";
		++it1;
	}
	cout << endl;

// 2.迭代器遍历
	set<int>::const_iterator it2 = s.cbegin();
	while (it2 != s.cend())
	{
		cout << *it2 << " ";
		++it2;
	}
	cout << endl;

// 3.迭代器遍历
	set<int>::reverse_iterator it3 = s.rbegin();
	while (it3 != s.rend())
	{
		cout << *it3 << " ";
		++it3;
	}
	cout << endl;

// 4.迭代器遍历
	set<int>::const_reverse_iterator it4 = s.crbegin();
	while (it4 != s.crend())
	{
		cout << *it4 << " ";
		++it4;
	}
	cout << endl;

// 5.范围for

	for (auto e : s)
	{
		cout << e << " ";
	}
	cout << endl;

	return 0;
}
```

## 3.2 容量

```c++
#include <iostream>
#include <set>
using namespace std;

int main()
{
	set<int> s;
	s.insert(2);
	s.insert(3);
	s.insert(6);
	s.insert(6);
	s.insert(6);

	cout << s.size() << endl;
	cout << s.empty() << endl;

	return 0;
}
```

## 3.3 删除

**迭代器删除：返回的是下一个迭代器。**

**传值删除：返回的是实际删除元素的个数。**

```c++
#include <iostream>
#include <set>
using namespace std;

int main()
{
	set<int> s;
	s.insert(2);
	s.insert(3);
	s.insert(6);
	s.insert(6);
	s.insert(6);

// 1.迭代器删除的必须是合法的位置
	set<int>::iterator it = s.find(2);
	if (it != s.end())
	{
		it = s.erase(it);
	}

	cout << "迭代器删除后的返回值:" << *it << endl;

	for (auto e : s)
	{
		cout << e << " ";
	}
	cout << endl;

// 2.传值删除就是有就删除无就不是删除。

	int i = s.erase(1);
	cout << "i : " << i << endl;

	i = s.erase(77);
	cout << "i : " << i << endl;

	i = s.erase(3);
	cout << "i : " << i << endl;

	for (auto e : s)
	{
		cout << e << " ";
	}
	cout << endl;

	return 0;
}
```

## 3.4其它

```c++
#include <iostream>
#include <set>
using namespace std;

int main()
{
	set<int> s;
	s.insert(2);
	s.insert(3);
	s.insert(6);
	s.insert(6);
	s.insert(6);

// 1.统计元素的个数
	cout << s.count(2) << endl;

// 2.清理空间
	s.clear();

	return 0;
}
```

**算法提供的 find函数只能是序列容器的。**

## 3.4map

**遍历**

```c++
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main()
{
	map<int, string> m;
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(2, "two"));
	m.insert(make_pair(3, "three"));
	m.insert(make_pair(4, "four"));
	m.insert(make_pair(5, "five"));

// 注意迭代器是指针类型
// 1.迭代器遍历
	map<int, string>::iterator it1 = m.begin();
	while (it1 != m.end())
	{
		cout << it1->first << " " << it1->second << endl;
		++it1;
	}
	cout << endl;

// 2.迭代器遍历
	map<int, string>::const_iterator it2 = m.cbegin();
	while (it2 != m.cend())
	{
		cout << it2->first << " " << it2->second << endl;
		++it2;
	}
	cout << endl;

// 3.迭代器遍历
	map<int, string>::reverse_iterator it3 = m.rbegin();
	while (it3 != m.rend())
	{
		cout << it3->first << " " << it3->second << endl;
		++it3;
	}
	cout << endl;

// 4.迭代器遍历
	map<int, string>::const_reverse_iterator it4 = m.crbegin();
	while (it4 != m.crend())
	{
		cout << it4->first << " " << it4->second << endl;
		++it4;
	}
	cout << endl;

// 注意范围for是对象
// 5.范围for
	for (auto e : m)
	{
		cout << e.first << " " << e.second;
	}
	cout << endl;

	return 0;
}
```

**统计次数**

```c++
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main()
{
	string str[]{ "西瓜","西瓜", "西瓜", "西瓜", "西瓜", "西瓜", "南瓜","南瓜", "南瓜", "南瓜", "南瓜", "南瓜", "北瓜"};
	map<string, int> m;

	for (const auto& e : str)
	{
		map<string, int>::iterator it = m.find(e);
		if (it != m.end())
		{
			it->second++;
		}
		else
		{
			m.insert(make_pair(e, 1));
		}
	}

	for (auto e : m)
	{
		cout << e.first << " " << e.second << " ";
	}
	cout << endl;

	return 0;
}
```

## 3.5[]

```c++
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main()
{
	map<string, int> m;
	pair<map<string,int>::iterator, bool> it = m.insert(make_pair("string", 1));
	if (it.second)
	{
		cout << it.first->first << endl;
		cout << it.first->second << endl;
	}

	return 0;
}
```

```c++
(*((this->insert(make_pair(k, mapped_type()))).first)).second
    (this->insert(make_pair(k, mapped_type()))
    // insert的的返回值是迭代器 + 布尔值
   ((this->insert(make_pair(k, mapped_type()))).first)         // 迭代器
(*((this->insert(make_pair(k, mapped_type()))).first)).second  // 迭代器第二个值
```













