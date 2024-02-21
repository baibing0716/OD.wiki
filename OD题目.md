https://www.cnblogs.com/blknemo/category/1671304.html
<hr/>

```
VLAN 资源池
输入1: 20-21,15,18,30,5-10
输入2：15
输出：5-10,18,20-21,30

// Online C++ compiler to run C++ program online
#include<iostream>
#include<vector>
#include<algorithm>
#include<iomanip>
#include<string>
#include<exception> 
#include<map>
using namespace std;
 
int main() {
    string input_str;
    cin >> input_str;
    
    int target;
    cin >> target;
    
    //逗号分割
    vector<string> v;
    while (input_str.find(",") != string::npos) {
        int found = input_str.find(",");
        v.push_back(input_str.substr(0, found));
        input_str = input_str.substr(found + 1);
    }    
    v.push_back(input_str);                           // 最后一个字符串也需要push进去
    
    // 分割单个字符串为数字（把涉及到的每一个数字都push到intput_nums）
    vector<int> intput_nums;
    for (auto x : v) {
        if (x.find("-") != string::npos) {
            int found = x.find("-");
            int small_num = std::stoi(x.substr(0, found-1));
            int big_num = std::stoi(x.substr(found + 1));
            for (int i=small_num; i <= big_num; i++) {
                intput_nums.push_back(i);
            }
        } else {
            intput_nums.push_back(std::stoi(x));        
        }
    }
       
    // 偷懒用下sort函数
    sort(intput_nums.begin(), intput_nums.end());
    
    // 删除target元素
    vector<int>::iterator it = intput_nums.begin();
    while(it!=intput_nums.end()) {
        if (*it == target) {
            it = intput_nums.erase(it);
        } else {
            it++;
        }
        
    }   
 
    // 组装输出------------------------------以下这段code设计巧妙
    string result = "";
    int i = 0;
    // 【在i - j区间内判断连续的数字】
    while (i < intput_nums.size()) {
        int first = intput_nums[i];                      // 如果是单个数字 直接转化为字符串 如果是连续数字 则表示连续数字的起始值
        int j = 1;
        while (j <= intput_nums.size() - 1 - i) {        // j的取值区间
            if (intput_nums[i] + j == intput_nums[i + j]) { // 判断在 i-j的取值区间内数字是否连续
                j++;
            } else {
                break;
            }
        }
        if (j == 1) { 
            result += std::to_string(first);
            result += ",";
            i++;                                            // 更新起始索引i的值
        } else {  
            result += std::to_string(first)+ "-" + std::to_string(first + j - 1) + ",";
            i = i + j;                                      // 更新起始索引i的值
        }
    }
   
    cout << result << endl;
    
    return 0;
}
```
<hr/>

```
输入：仅包含数字、大小写字母的字符串，求包含最长的非严格递增连续的数字序列的长度
输入：abc2234019A334bc              【2234】
输出：4

// Online C++ compiler to run C++ program online
#include<iostream>
#include<vector>
#include<algorithm>
#include<iomanip>
#include<string>
#include<exception> 
#include<map>
using namespace std;
 
int main() {
    string input_str;
    cin >> input_str;
            
    int maxLength = 0;
    int length = 0;
    char maxChar = '0';  // 存储上一个数字字符
    for (int i = 0; i < input_str.length(); i++) {
        char c = input_str[i];
        if (c >= maxChar && c <= '9') {  // 是数字，且大于上一个数字
            length++;
            maxChar = c;
            if (length > maxLength) {
                maxLength = length;
            }
        } else if (c >= '0' && c <= '9') {  // 是数字，但小于上一个数字
            length = 1;
            maxChar = c;
        } else {  // 如果不是数字
            length = 0;
            maxChar = '0';
        }
    }
    
    cout << maxLength << endl;
    
    return 0;
}
思路：如果curChar不是数字，当前长度直接置为0，上一个数字也置为0
      如果是curChar是数字，且curChar大于上一个数字，当前长度+1, 最大长度比较，更新上一个数字
      如果是curChar是数字，且curChar小于上一个数字，当前长度置1，只更新上一个数字
```
<hr/>

```
// 求字符串的最长公共前缀
--------------------------------------解法一------------------------------------------
（1） 横向扫描    要求所有的字符串的公共最长子串 则先解决两个两个串的公共前缀
    // 先求出两个串的公共前缀
    string longestCommonPrefix(const string& s1,  const string& s2)
    {
        int length = min(s1.size(), s2.size());
        int index = 0;
        for (int i = 0; i < length; i++) {
            if (s1[i] != s2[i]) {
                break;
            }
            index++;                
        }
        return s1.substr(0, index);
    }
    // 遍历所有串 记录最长公共前缀
    string longestCommonPrefix(vector<string>& strs) {
        if (strs.size() == 0) {
            return "";
        }
        int count = strs.size();
        string prefix = strs[0];
        for (int i = 1; i < count; i++) {
            // 将求出的公共前缀 与当前串比较
            prefix = longestCommonPrefix(prefix, strs[i]);
            // 如果有一次求出的公共前缀是""则直接退出---好好理解下因为有一次为空 说明最长的前缀就是“”
            if (!prefix.size()) {
                break;
            }
        }
        return prefix;
    }
--------------------------------------解法二------------------------------------------
（2） 纵向扫描 ---从前向后遍历所有字符串的第1列，比较相同列上字符是否相同，相同继续比较下一列 不同：则当前不属于公共前缀
    string longestCommonPrefix(vector<string>& strs) {
        if (strs.size() == 0) {
            return "";
        }
        int len = strs[0].length();             // 因为最长的公共前缀不可能超过某个元素的长度，所以随便取一个即可
        int cnt = strs.size();                  // 统计串的个数
        for (int i = 0; i < len; i++) {
            char c = strs[0][i];                 // 取出第一个字符串的 某列的字符
            for (int j = 1; j < cnt; ++j) {
                if (c != strs[j][i] || i == strs[j].size()) {     // 如果i已经达到某个字符串的尾部则直接截取
                    return strs[0].substr(0, i);
                }
            }
        }
        return strs[0];
    }
--------------------------------------解法三------------------------------------------
（3） 分治法
string longestCommonPrefix(vector<string>& strs) {
    if (!strs.size()) {
        return "";
    }
    else {
        return longestCommonPrefix(strs, 0, strs.size() - 1);
    }
}

string longestCommonPrefix(const vector<string>& strs, int start, int end) {    // 分解操作
    if (start == end) {
        return strs[start];
    }
    else {
        int mid = (start + end) / 2;
        string lcpLeft = longestCommonPrefix(strs, start, mid);
        string lcpRight = longestCommonPrefix(strs, mid + 1, end);
        return commonPrefix(lcpLeft, lcpRight);
    }
}
string commonPrefix(const string& lcpLeft, const string& lcpRight) {           // 合并操作
    int minLength = min(lcpLeft.size(), lcpRight.size());
    for (int i = 0; i < minLength; ++i) {
        if (lcpLeft[i] != lcpRight[i]) {
            return lcpLeft.substr(0, i);
        }
    }
    return lcpLeft.substr(0, minLength);
}
--------------------------------------解法四------------------------------------------
 // (4) 二分法 ----找出所有串的最小长度 在[0, minLength]进行二分查找 
string longestCommonPrefix(vector<string>& strs) {
    if (!strs.size()) {
        return "";
    }
    int minLength = min_element(
                        strs.begin(), strs.end(), 
                        [](const string& s, const string& t) {return s.size() < t.size();})->size();
    int low = 0, high = minLength;
    while (low < high) {
        int mid = (high - low + 1) / 2 + low;
        if (isCommonPrefix(strs, mid)) {
            low = mid;
        }
        else {
            high = mid - 1;
        }
    }
    return strs[0].substr(0, low);
}

bool isCommonPrefix(const vector<string>& strs, int length) {
    string str0 = strs[0].substr(0, length);          // 把第一个串截取到 [0, minLength]范围内
    int count = strs.size();
    for (int i = 1; i < count; ++i) {
        string str = strs[i];
        for (int j = 0; j < length; ++j) {
            if (str0[j] != str[j]) {                  // 把第一个串的各个字符与其它串的各个字符进行比较
                return false;
            }
        }
    }
    return true;
}
```