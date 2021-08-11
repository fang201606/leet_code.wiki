# 队列：先入先出的数据结构



首先介绍 `先入先出` (FIFO) 及其在队列中的工作方式。



学习目标：

- 理解 `FIFO` 和 `队列` 的定义；
- 能够自己实现队列；
- 熟悉内置队列结构；
- 使用队列来解决简单的问题；



## 先入先出的数据结构

<img src="../_media/screen-shot-2018-05-03-at-151021.png" alt="队列示例" style="zoom: 50%;" />



在 FIFO 数据结构中，将 `首先处理添加到队列中的第一个元素` 。

如上图所示，队列是典型的 FIFO 数据结构。插入(insert) 操作也称作入队 (enqueue) ，新元素始终被添加在 `队列的末尾` 。删除 (delete) 操作也称为出队 (dequeue) 。只能移除 `第一个元素` 。

 

## 队列 - 实现

为了实现队列，可以使用动态数组和指向队列头部的索引。如上所述，队列应支持两种操作：入队和出队。入队会向队列追加一个元素，而出队会删除一个元素。所以需要有个索引来指出起点。

```php
<?php

class MyQueue
{
    private $data = [];
    private $p_start = 0;

    public function enQueue($x)
    {
        $this->data[] = $x;
        return true;
    }

    public function deQueue()
    {
        if ($this->p_start >= count($this->data)) {
            return false;
        }
        $this->p_start++;
        return true;
    }

    public function getVal()
    {
        if ($this->p_start >= count($this->data)) {
            return false;
        }
        return $this->data[$this->p_start];
    }
}
```

### 缺点

上面的实现很简单，但在某些情况下效率很低。随着指针的移动，浪费了越来越多的空间。当有空间限制时，这将是难以接受的。

