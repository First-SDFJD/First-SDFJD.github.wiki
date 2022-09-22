Welcome to the First-SDFJD.github wiki!
# 排序
## 归并排序
```cpp
//lmt代码（递归版）
#include<iostream>
using namespace std;
int a[142857],b[142857];
inline void merge_sort(int l,int r)
{
     if(l==r)
    {
	return;
    }
    int mid=(l+r)>>1;
    merge_sort(l,mid);
    merge_sort(mid+1,r);
    int j=l,k=mid+1;
    for(int i=l;i<=r;i++)
    {
	if(j<=mid&&k<=r)
        {
	    b[i]=min(a[j],a[k]);
	    f(a[j]<a[k])
            {
		j++;
            }
            else
            {
		k++;
	    }
    }
        else if(j>mid)
        {
	    b[i]=a[k];
	    k++;
	}
        else
        {
	    b[i]=a[j];
	    j++;
	 }
     }
    for(int i=l;i<=r;i++)
    {
	a[i]=b[i];
    }
}
int main()
{
	int n;
	cin>>n;
	for(int i=1;i<=n;i++)
        {
	    cin>>a[i];
	}
	merge_sort(1,n);
	for(int i=1;i<=n;i++)
        {
	    cout<<a[i]<<" ";
	}
	return 0;
}
```
```cpp
//lmt代码（非递归般）
#include<bits/stdc++.h>
#include<ext/pb_ds/priority_queue.hpp>
#define il inline
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
il int read()
{
	int ans=0,flag=1;
	char ch=getchar();
	while(!isdigit(ch))
    {
        if(ch=='-')
            flag=-1;
        ch=getchar();
    }
	while(isdigit(ch))
    {
        ans=(ans<<3)+(ans<<1)+(ch^48)；
        ch=getchar();
    }
	return ans*flag;
}
il string reads()
{
	string ans="";char ch=getchar();
	while(!isalpha(ch))ch=getchar();
	while(isalpha(ch))ans+=ch,ch=getchar();
	return ans;
}
il char readc()
{
	char ch=getchar();
	while(!isalpha(ch))ch=getchar();
	return ch;
}
il int sqr(int x)
    {
        return x*x;
    }
void write(int x)
{
	if(x<0)putchar('-'),x=-x;
	if(x>9)write(x/10);
	putchar(x%10+'0');
	return;
}
const int N=1e5+7;
int n;
int a[N],b[N];
void merge(int st1,int ed1,int st2,int ed2)
{
	int pos1=st1,pos2=st2,cnt=0;
	while(pos1!=ed1+1&&pos2!=ed2+1)
        b[++cnt]=a[pos1]<a[pos2]?a[pos1++]:a[pos2++];
	for(;pos1<=ed1;pos1++)
        b[++cnt]=a[pos1];
    for(;pos2<=ed2;pos2++)
        b[++cnt]=a[pos2];
	for(int i=0;i<cnt;i++)
        a[st1+i]=b[i+1];return;
}
int main()
{
	n=read();
	for(int i=1;i<=n;i++)
        a[i]=read();
	for(int i=1,tot;i<=n;i++,tot=0)
    {
		for(int j=i;lowbit(j)!=1;j>>=1,tot++);
		for(int j=1;j<=tot;j++)
            merge(i-(1<<j)+1,i-(1<<j-1),i-(1<<j-1)+1,i);
	}
	for(int i=20,lst=0;i>=0;i--)
    {
		if(n&(1<<i))
        {
			if(!lst)
            {
                lst=(1<<i);
                continue;
            }
			merge(1,lst,lst+1,lst+(1<<i));lst+=(1<<i);
		}
	}
	for(int i=1;i<=n;i++)printf("%d ",a[i]);
	return 0;
}
```

