# Quick Tour

Lingo (Linq-In-Go) Is Inspired By The Likes Of C# Linq And Java Streams, Trying To Provide A Unified Set Of Extensions To Help Developers Query Their Data Stored In Slices And Arrays Of Any Kind With Ease And Comfort.

### Lingo Is Easy!
<img width="1273" height="359" alt="Lingo5" src="https://github.com/user-attachments/assets/6b230dc5-01f7-47ad-b358-a1949f75c6b3" />



### Lingo Is Efficient! 
50,000,000 Records Queried And Validated In Less Than 5 Seconds (Available In Test Files)
<img width="1178" height="308" alt="Lingo6" src="https://github.com/user-attachments/assets/eed784b1-ecd0-4177-91a0-71108734ff15" />

### Lingo Has A Rich Syntax!
<img width="1287" height="465" alt="Screenshot from 2026-05-06 21-03-58" src="https://github.com/user-attachments/assets/d6ebf9cb-6a20-4a91-bb2d-aa6e9f019e47" />



**Focus On The Problem You Want To Solve!**

_go get github.com/malikhan-dev/lingo@latest_

_go mod tidy_

**And Stay Tuned For More.**

# Queryable[T] Type
A Generic Struct Containing A List Of Data ([]T) And A List Of Errors ([]error). This Is The Type Thats Passed Between Extensions Such As Where, All, AllOrDefault(). And The Collectors Unwrap This Type To A []result and []error.



<img width="480" height="270" alt="Screenshot from 2026-05-07 11-06-07" src="https://github.com/user-attachments/assets/5a8c20c2-9f87-46d5-a1c6-93703da09de8" />


# From([]T)
This Function Generates A Queryable[T] Type. Usually Used At The Begining Of A Chained Syntax To Start The Chains. It Accepts An Slice Of []T As Input And Returns A Pointer To A Queryable[T] Type.