# Performance Concerns

quick write up about the performance of scheduler.hpp (no benchmark data here yet).

## current implementation
 
the impl is a min_heap which uses binary search for removing, specifically STL [std::push_heap](https://en.cppreference.com/w/cpp/algorithm/push_heap), [std::pop_heap](https://en.cppreference.com/w/cpp/algorithm/pop_heap) and [std::make_heap](https://en.cppreference.com/w/cpp/algorithm/make_heap).

push_heap is very fast, it simply swaps the [0] with [n] if [0] > [n]. this makes insertion as fast as possible

pop_heap is slow, it swaps [0] with [n], but it then has to find the next valid entry to put at [0], this uses binary search. this makes removing events do a lot of work.

a better explanation can be found [here](https://comp.lang.cpp.moderated.narkive.com/8zPWNbWP/surprising-pop-head-performance-compared-to-push-heap#post5)

## insertion sort

another way to implement scheduler is to have the array of events sorted at all time, i don't think this is a good idea however. on every insert, binary search (ideally) would be performed to find the correct insertion point. once found, all the entries need to be shifted to the right from the insertion point, this is worse if an event is added that needs to be fired sooner than everything else.

it's very common for events to be inserted with a small value, this emulates delays. an example could be a timer or DMA delay before starting, so likely the event will be placed at the start. this is known so can be slightly optimised for by instead of binary search from the middle of the event queue, instead start from [0] and work the way up. the cost of all the moves is still there though...

removing events is the same problem. no comparison between events is needed, only needing to move all entries [0+1] down by 1.

## known info about events

something that is known about a lot of events is that are repeating events, meaning that once the event fires, the event will be added back.

i don't think this can be used as an optimisation with min_heap impl.

## final

overall, the performance of the scheduler is very good and i am happy with it. also to note, this is the same approach that dolphin-emu uses and has done for years.

however i will try to think up with a more specialised version which can use known info about events, such as them repeating.