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

**[] 插入+修改  或者 修改。  一般不用进行查找。**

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
    (this->insert(make_pair(k, mapped_type()))                 // // insert的的返回值是迭代器 + 布尔值
   ((this->insert(make_pair(k, mapped_type()))).first)         // 迭代器
(*((this->insert(make_pair(k, mapped_type()))).first)).second  // 迭代器第二个值
```

```c++
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main()
{
	map<string, int> m;
	string str[]{ "西瓜","西瓜", "西瓜", "西瓜", "西瓜", "西瓜", "南瓜","南瓜", "南瓜", "南瓜", "南瓜", "南瓜", "北瓜" };
	for (auto& e : str)
	{
		pair<map<string, int>::iterator, bool> ret = m.insert(make_pair(e, 1));
		if (!ret.second)
		{
			ret.first->second++;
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

```c++
#include <iostream>
#include <map>
#include <string>
using namespace std;

void print(const map<string, int>& m)
{
	for (auto e : m)
	{
		cout << e.first << " " << e.second << " ";
	}
	cout << endl;
}

int main()
{
	map<string, int> m;
	string str[]{ "西瓜","西瓜", "西瓜", "西瓜", "西瓜", "西瓜", "南瓜","南瓜", "南瓜", "南瓜", "南瓜", "南瓜", "北瓜" };
	for (auto& e : str)
	{
		// 1.水果不在则插入， insert pair<str,0>; 返回插入对象的迭代器的value值的引用
		// 2.水果在，返回已在位置的迭代器的value值
		m[e]++; // 
		/*
		 auto it = m.insert(e,int()); // 迭代 + bool
		 it.first; // 迭代器
		 first.second; // 迭代器的二个值
		*/
		// insert
	}

	print(m);

	m["香蕉"];  // 插入 返回key对应value的引用
	print(m);

	m["香蕉"] = 2; // 修改
	print(m);

	cout << m["香蕉"] << endl; // 查找
	print(m);

	m["哈密瓜"] = 5; // 插入+修改
	print(m);

	return 0;
}
```

**1. 增加 insert []**

**2. 删除 erase**

**3. 插入 find**

**4 改 []**

**5 遍历**



## 3.6删除

```c++
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main()
{
	map<string, int> m;
	m.insert(make_pair("one", 1));
	m.insert(make_pair("two", 2));
	m.insert(make_pair("three", 3));
	m.insert(make_pair("four", 4));
	m.insert(make_pair("five", 5));
	m.insert(make_pair("six", 6));

	for (auto e : m)
	{
		cout << e.first << " " << e.second << " ";
	}
	cout << endl;

	string str("one");
	auto it = m.find(str);

	auto it2 = m.erase(it);

// 迭代器删除，返回的是下一个元素的位置
	cout << it2->first << endl;
	cout << it2->second << endl;

	for (auto e : m)
	{
		cout << e.first << " " << e.second << " ";
	}
	cout << endl;


	return 0;
}
```

```c++
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main()
{
	map<string, int> m;
	m.insert(make_pair("one", 1));
	m.insert(make_pair("two", 2));
	m.insert(make_pair("three", 3));
	m.insert(make_pair("four", 4));
	m.insert(make_pair("five", 5));
	m.insert(make_pair("six", 6));

	for (auto e : m)
	{
		cout << e.first << " " << e.second << " ";
	}
	cout << endl;

	string str("one");

	auto it2 = m.erase(str);

// 元素删除，是删除了几个的
	cout << "it2:" << it2 << endl;

	for (auto e : m)
	{
		cout << e.first << " " << e.second << " ";
	}
	cout << endl;


	return 0;
}
```

## 3.7 multiset

```c++
#include <iostream>
#include <set>
#include <string>
using namespace std;

int main()
{
// 允许键值冗余
	multiset<int> m;
	m.insert(1);
	m.insert(1);
	m.insert(22);
	m.insert(22);
	m.insert(33);
	m.insert(33);

	for (auto e : m)
	{
		cout << e << " ";
	}
	cout << endl;

	return 0;
}
```

## 3.8 multimap

**multi_map和map和区别上上面是一样的
附加的是multimap没有operator[]，因为当有多个相同的key是，不知道返回哪个key对应的valuel**

```c++
#include <iostream>
#include <set>
#include <map>
#include <string>
using namespace std;

int main()
{
	multimap<int, string> m;
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));
	m.insert(make_pair(1, "one"));

	for (auto e : m)
	{
		cout << e.first << " " << e.second << endl;
	}

	return 0;
}
```

# 4.1 AVL 树

**1搜索二叉树**

**2.要求树的左右子树的高度差不超过1，树左子树和右子树也满足高度差不超过1.(当前树及所有子树都要满足前面的要求**

**3.为了方便，我们引入平衡因子。  右子树高度-左子树高度。**

```c++
#include <iostream>
using namespace std;

template<class K, class V>
struct AVLTreeNode
{
	AVLTreeNode<K, V>* _left;
	AVLTreeNode<K, V>* _right;
	AVLTreeNode<K, V>* _parent;
	int _bf;
	pair<K, V> _kv;

	AVLTreeNode(const pair<K, V>& kv)
		:_left(nullptr)
		,_right(nullptr)
		,_parent(nullptr)
		,_bf(0)
		,_kv(kv)
	{}
};

template<class K, class V>
class AVLTree
{
	using Node = AVLTreeNode<K, V>;
public:
	// 1.插入节点只会影响它的祖先
	// 2.也不是所有的祖先都会受到印象
	//   cur是parent的左,parent->bf--
	//   cur是parent的右,parent->bf++
	// 3.如果parent->bf==0 parent的高度不变，更新完成。说明parent的bf是1或者-1。变成零把parent低的那边填上了，高度不变，对上层没有影响
	// 4.更新完成parent的bf==1或者parent==-1, parent高度变了继续往上更新。 更新前parent的bf=0,现在-1 or 1.上层有影响继续更新。
	// 5.更新完成parent的bf, 如果parent的bf==2或者parent==-2,出现了问题，现在需要旋转处理
	bool insert(const pair<K, V>& kv)
	{
		if (_root == nullptr)
		{
			_root = new Node(kv);
			return true;
		}
		
		Node* parent = nullptr;
		Node* cur = _root;
		while (cur)
		{
			if (cur->_kv.first < kv.first)
			{
				parent = cur;
				cur = cur->_right;
			}
			else if (cur->_kv.first > kv.first)
			{
				parent = cur;
				cur = cur->_left;
			}
			else
			{
				return false;
			}
		}

		cur = new Node(kv);
		if (parent->_kv.first < kv.first)
		{
			parent->_right = cur;
			cur->_parent = parent;
		}
		else
		{
			parent->_left = cur;
			cur->_parent = parent;
		}

		// 更新平衡因子
		while (parent)
		{
			if (cur == parent->_right)
			{
				parent->_bf++;
			}
			else
			{
				parent->_bf--;
			}

			if (parent->_bf == 0)
			{
				// 高度不变
				break;
			}
			else if (parent->_bf == 1 || parent->_bf == -1)
			{
				// 继续往上更新
				cur = parent;
				parent = parent->_parent;
			}
			else if (parent->_bf == 2 || parent->_bf == -2)
			{
				// 出现问题，需要选择
				// 1.旋转完成之后还是搜索树
				// 2.旋转完成之后还是平衡
				// 
				// 左单旋:parent=2
				// 1.subR的左边给成parent的右边
				// 2.parent变成subR的右边

				/*
				  x 
				    x 
			          x	
				*/
				if (parent->_bf == 2) 
				{
					if (cur->_bf == 1)
					{
						RotateL(parent);
					}
					else if (cur->_bf == -1)
					{
						RotateRL(parent);
					}

				}
				/*
					  x
					x
				  x
				*/
				else if (parent->_bf == -2)
				{
					if (cur->_bf == -1)
					{
						RotateR(parent);
					}
					else if (cur->_bf == 1)
					{
						RotateLR(parent);
					}
				}

				break;
			}
		
		}
		return true;
	}

	void RotateL(Node* parent)
	{
		Node* pparent = parent->_parent;
		Node* subR = parent->_right;
		Node* subRL = subR->_left;

		parent->_right = subRL;
		if (subRL)  // subRL不是空的时候需要指向父亲节点
			subRL->_parent = parent;

		subR->_left = parent;
		parent->_parent = subR;

		// 1.parent是_root,现在subR是整棵树的根
		// 2.parent为根的树只是整颗树中的子树，改变链接关系，那么subR要顶替他的位置
		if (parent == _root)
		{
			_root = subR;
			subR->_parent = nullptr;
		}
		else
		{
			if (pparent->_left == parent)
				pparent->_left = subR;
			else
				pparent->_right = subR;

			subR->_parent = pparent;
		}

		parent->_bf = subR->_bf = 0;
	}

	void RotateR(Node* parent)
	{
		Node* sunL = parent->_left;
		Node* sunLR = sunL->_right;
		Node* pparent = parent->_parent;

		parent->_left = sunLR;
		if (sunLR)
			sunLR->_parent = parent;

		sunL->_right = parent;
		parent->_parent = sunL;

		if (parent == _root)
		{
			_root = sunL;
			sunL->_parent = nullptr;
		}
		else
		{
			if (pparent->_left == parent)
				pparent->_left = sunL;
			else
				pparent->_right = sunL;

			sunL->_parent = pparent;
		}

		parent->_bf = sunL->_bf = 0;
	}

	void RotateLR(Node* parent)
	{
		Node* subL = parent->_left;
		Node* subLR = subL->_right;
		int bf = subLR->_bf;

		RotateL(subL);
		RotateR(parent);

		if (bf == 1)
		{
			parent->_bf = 0;
			subL->_bf = -1;
			subLR->_bf = 0;
		}
		else if (bf == -1)
		{
			parent->_bf = 1;
			subL->_bf = 0;
			subLR->_bf = 0;
		}
		else if(bf == 0)
		{
			parent->_bf = 0;
			subL->_bf = 0;
			subLR->_bf = 0;

		}
	}

	void RotateRL(Node* parent)
	{
		Node* subR = parent->_right;
		Node* subRL = subR->_left;

		int bf = subRL->_bf;

		RotateR(parent->_right);
		RotateL(parent);

		if (bf == -1)
		{
			parent->_bf = 0;
			subR->_bf = 1;
			subRL->_bf = 0;
		}
		else if (bf == 1)
		{
			subR->_bf = 0;
			parent->_bf = -1;
			subRL->_bf = 0;
		}
		else if (bf == 0)
		{
			subR->_bf = 0;
			parent->_bf = 0;
			subRL->_bf = 0;
		}

	}
	void Inorder() const
	{
		InorderHelper(_root);
	}

	bool IsBalance() const
	{
		return IsBalanceHelper(_root) != -1;
	}

	

private:
	void InorderHelper(const Node* root) const
	{
		if (root == nullptr)
			return;

		InorderHelper(root->_left);
		cout << root->_kv.first << " " << root->_kv.second << endl;
		InorderHelper(root->_right);
	}

	int IsBalanceHelper(const Node* root) const
	{
		if (root == nullptr)
			return 0;

		// 获取左子树高度
		int leftHeight = IsBalanceHelper(root->_left);

		// 左子树不平衡
		if (leftHeight == -1)
			return -1;

		// 获取右子树高度
		int rightHeight = IsBalanceHelper(root->_right);

		// 右子树不平衡
		if (rightHeight == -1)
			return -1;

		// 计算真实的平衡因子
		int bf = rightHeight - leftHeight;

		// 判断平衡因子是否正确
		if (bf != root->_bf)
		{
			cout << root->_kv.first << " 平衡因子异常" << endl;
			return -1;
		}

		// 判断当前节点是否平衡
		if (bf > 1 || bf < -1)
		{
			cout << root->_kv.first << " 节点不平衡" << endl;
			return -1;
		}

		// 返回当前子树的高度
		return (leftHeight > rightHeight ? leftHeight : rightHeight) + 1;
	}

private:
	Node* _root = nullptr;
};

int main()
{
	int a[] = { 16, 3, 7, 11, 9, 26, 18, 14, 15 };

	AVLTree<int, int> t;

	for (auto e : a)
	{
		t.insert(make_pair(e, e));

		cout << "插入 " << e << " : "
			<< (t.IsBalance() ? "平衡" : "不平衡")
			<< endl;
	}

	t.Inorder();

	return 0;
}
```

# 4.2 红黑树

