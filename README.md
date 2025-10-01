#include <bits/stdc++.h>
using namespace std;
class CustomStack {
private:
    vector<int> stack, inc;
    int maxSize;
public:
    CustomStack(int maxSize) {
        this->maxSize = maxSize;
        inc.resize(maxSize, 0);
    }
    void push(int x) {
        if ((int)stack.size() < maxSize)
            stack.push_back(x);
    }
    int pop() {
        if (stack.empty()) return -1;
        int idx = stack.size() - 1;
        int res = stack.back() + inc[idx];
        stack.pop_back();
        if (idx > 0) inc[idx-1] += inc[idx];
        inc[idx] = 0;
        return res;
    }
    void increment(int k, int val) {
        int idx = min(k, (int)stack.size()) - 1;
        if (idx >= 0) inc[idx] += val;
    }
};
