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
            int small_num = std::stoi(x.substr(0, found+1));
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
 
    // 组装输出
    string result = "";
    int i = 0;
    while (i < intput_nums.size()) {
        int first = intput_nums[i];
        int j = 1;
        while (j <= intput_nums.size() - 1 - i) {
            if (intput_nums[i] + j == intput_nums[i + j]) {
                j++;
            } else {
                break;
            }
        }
        if (j == 1) { 
            result += std::to_string(first);
            result += ",";
            i++;
        } else {  
            result += std::to_string(first)+ "-" + std::to_string(first + j - 1) + ",";
            i = i + j;
        }
    }
   
    cout << result << endl;
    
    return 0;
}
```
