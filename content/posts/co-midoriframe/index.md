---
title: "Midoriframe: 计组五级流水线的领域特定语言"
slug: "co-midoriframe"
date: 2026-11-28T17:28:37+08:00
draft: false
tags: ["想法"]
categories: ["计算机组成", "程序语言"]
author: "PresKirimaSyaro"
showToc: true
TocOpen: false
description: ""
summary: "midoriframe 的简介，设计想法和一些理论问题"
comments: true
weight: 200
---

## Midoriframe 是什么

midoriframe 是我设计的一个面向计组五级流水线的**领域特定语言**。
使用 midoriframe，你只需要描述每条指令在各级流水线的计算行为，
编译器可以自动分析阻塞与转发，生成可以仿真的 verilog 五级流水线工程。

例如，指令 `lw` 的代码：

```mdr
lw {
    match(ins[31:26] == 6'h23);
    base: 5 = ins[25:21];
    rt: 5 = ins[20:16];
    off: 16 = ins[15:0];

    D {
        update 32'd1 << rt;
    }

    addr: 32;
    E {
        addr = grf_read(base) + {{16{off[15]}}, off};
    }
    M {
        yield dm_read(addr, 4);
    }
}
```

对于复杂的课上添加指令，midoriframe 也可以很简单的描述，例如对于下面这两条指令：

### P5-Q20 · ccc

编码为 `000000 rs rt rd 00000 110101`。比较 `rs` 的前导零数与 `rt` 的前导一数。前者严格更大时取 `rs` 的高半字与 `rt` 的低半字，否则交换来源。

**题面 RTL**

```verilog
zeros = 0; ones = 0; stop_rs = 0; stop_rt = 0;
for (i = 31; i >= 0; i = i - 1) begin
    if (!stop_rs && !a[i]) zeros = zeros + 1;
    else stop_rs = 1;
    if (!stop_rt && b[i]) ones = ones + 1;
    else stop_rt = 1;
end
GRF[rd] <= zeros > ones ? {a[31:16], b[15:0]} : {b[31:16], a[15:0]};
```

这里 `a = GRF[rs]`，`b = GRF[rt]`。计数最大为 32，使用 6 位即可。

**对应的 MDR 代码**

```mdr
ccc {
    match(ins[31-:6] == 6'd0 && ins[10:6] == 5'd0 && ins[0+:6] == 6'h35);
    rs: 5 = ins[25:21];
    rt: 5 = ins[20:16];
    rd: 5 = ins[15:11];
    D { update 32'd1 << rd; }
    E {
        a: 32 = grf_read(rs);
        b: 32 = grf_read(rt);
        zeros: 6 = 0;
        ones: 6 = 0;
        stop_rs: 1 = 0;
        stop_rt: 1 = 0;
        for (i = 31; i >= 0; i = i - 1) {
            if (!stop_rs && !a[i]) zeros = zeros + 1;
            else stop_rs = 1;
            if (!stop_rt && b[i]) ones = ones + 1;
            else stop_rt = 1;
        }
        yield zeros > ones ? {a[31:16], b[15:0]} : {b[31:16], a[15:0]};
    }
}
```

### P5-M10 · lwxsel

编码为 `110111 base rt offset16`。偏移量以字为单位。把读出的字与旧 `rt` 异或。如果最高位为 1 就写 `rt`，否则用异或结果的低四位决定目的寄存器。两条路径都写原始读数。

**题面 RTL**

```verilog
address = GRF[base] + {{14{offset[15]}}, offset, 2'b00};
word = DM[address[31:2]];
mixed = word ^ GRF[rt];
if (mixed[31]) GRF[rt] <= word;
else GRF[mixed[3:0]] <= word;
```

**对应的 MDR 代码**

```mdr
lwxsel {
    match(ins[31-:6] == 6'b11_0111);
    base: 5 = ins[25:21];
    rt: 5 = ins[20:16];
    off: 16 = ins[15:0];
    D { update (32'd1 << rt) | 32'h0000_ffff; }

    addr: 32;
    E { addr = grf_read(base) + {{14{off[15]}}, off, 2'b00}; }
    M {
        word: 32 = dm_read(addr, 4);
        mixed: 32 = word ^ grf_read(rt);
        yield word;
        if (mixed[31]) update 32'd1 << rt;
        else update 32'd1 << mixed[3:0];
    }
}
```

工程源码和语法规范详见 [https://github.com/PresKirimaSyaro/midoriframe/](https://github.com/PresKirimaSyaro/midoriframe/)，这里简要介绍设计的一些想法和思路

## 面向语言编程

你可能听说过面向对象编程（Object Oriented Programming, OOP），
**面向语言编程**（Language Oriented Programming，LOP）指的也是一种编程模式。
面向对象编程将系统处理的元素看作一个个对象，
而面向语言编程则是将需要解决的问题形式化为一种语言，
通过实现这个语言的解释器 / 编译器解决问题。

那么回到计组的五级流水线工程，是否可以设计一种领域特定语言（Domain-Specific Language, DSL），
通过面向语言编程解决加指令的问题呢？

显然是可以的，midoriframe 就是一门为了解决流水线 cpu 加指令问题的 DSL。
实现语言的编译器有一种通用的工程化方法，AI 也非常擅长实现这些工程化的部分。
（或许在 AI 时代，LOP 会大放异彩？~）

但是在设计语言时，还有很多问题需要考虑，并不只是一个编译器 / 解释器能解决的。

## 阻塞与转发的协议

理论课上介绍的指令之间的阻塞和转发决策方式是构建出转发矩阵，
然而在实现中，我们只需要记录各级流水线的指令的写入动作，包括这些：
+ 可能写入的寄存器集合
+ 最坏还有几个上升沿才能产生写入结果
+ 要写入的值（如果已经产生的话）

每条指令在IF/ID时就可以读取后续流水级的 promise 数据判断是否需要阻塞，
需要使用某个寄存器值的时候，也可以通过读取后续流水级的 promise 得知该寄存器是否有还未兑现的写入，
保证所使用的值是最新的。这样就可以实现转发提供数据和接受数据的逻辑分离

我在 [P5课下的博客](https://preskirimasyaro.github.io/posts/co-pipeline-cpu-1/) 中详细介绍了这种方法

对于有多个可能写入的寄存器目标的指令，以及产生写入值的时间在D级无法确定的指令，
为了做到结构上的最少阻塞（这里排除了语义上的最少阻塞，例如 `and $8, $0, $9` 实际上不依赖 `$9` 的值），
在编译期就必须精确地确定指令在每一流水级时可能写入的寄存器集合和最坏产生写入值的时间。

例如对于指令 `lwxsel` ：
```verilog
address = GRF[base] + {{14{offset[15]}}, offset, 2'b00};
word = DM[address[31:2]];
mixed = word ^ GRF[rt];
if (mixed[31]) GRF[rt] <= word;
else GRF[mixed[3:0]] <= word;
```
这个指令写入的目标必须到M级才能确定，当该指令在M级之前的时候，这条指令后面的指令依赖的寄存器值但凡有可能被写入，就需要判断时间是否来得及转发。如果来不及就必须阻塞。

对于 `lwxsel`，可能写入的寄存器编号集合是：$\{0,1,...,15\} \cup \{rt(I)\}$。

我们在加指令时必须通过RTL精确地分析出这个集合，不能直接按照“32个寄存器都有可能”来阻塞。

例如我们将指令的RTL改成下面这样：
```verilog
address = GRF[base] + {{14{offset[15]}}, offset, 2'b00};
word = DM[address[31:2]];
mixed = word ^ GRF[rt];
if (word^word==32'b0) GRF[31] <= word;
else GRF[mixed[3:0]] <= word;
```
通过分析，我们很容易知道这个指令必定只会写 31 号寄存器。

那么这个过程是否能让编译器自动推导这些信息呢？

答案是可以，但是一般除了朴素枚举之外没有“快速且通用”的办法，除非 $P=NP$ 。
而朴素枚举的时间并不是编译器能够承受的。
也就是说，如果完全不提供任何信息，编译器在短时间内无法做到对于任何情况精确地推断出每一级流水线的可能目标集合。

因此这里设计了 update，通过一个 32 位整数位图来手动指定可能写入的目标寄存器集合。

```mdr
lwxsel {
    match(ins[31-:6] == 6'b11_0111);
    base: 5 = ins[25:21];
    rt: 5 = ins[20:16];
    off: 16 = ins[15:0];
    D { update (32'd1 << rt) | 32'h0000_ffff; }

    addr: 32;
    E { addr = grf_read(base) + {{14{off[15]}}, off, 2'b00}; }
    M {
        word: 32 = dm_read(addr, 4);
        mixed: 32 = word ^ grf_read(rt);
        yield word;
        if (mixed[31]) update 32'd1 << rt;
        else update 32'd1 << mixed[3:0];
    }
}
```

这里必须在代码中显式地写出 `D { update (32'd1 << rt) | 32'h0000_ffff; }`，用来精确地给出可能目标集合。

下面证明编译器推导某个寄存器是否可能被写入是 $NP$ 完全的。

## 时间复杂性的证明

### 问题的形式化

先确定编译器处理的对象，描述指令的程序最终会被综合成电路，
因此肯定不能出现无限循环、无限递归这种情况。
更进一步地，由于每条指令实际上描述的部分都是其中的组合逻辑部分，
时序逻辑是由编译器编译中生成的。
所以可以认为编译器处理的程序是**无循环、无递归、在有限步内可以运行结束的程序**。

> 实际上 midoriframe 程序和 verilog 代码都支持循环，verilog 还支持有限递归。
>
> 但是它们的循环实际上都限制起点、终点和步长必须在编译期确定，因此这些循环都可以被展开，
> 可以当作没有循环来分析，
> 有限步的递归也是同理。

那么编译器能确定什么？编译器通常被要求在有限时间内产出编译产物，
因此编译器能够解决的问题必须是**可判定的**。
进一步地，通常还需要这个问题有时间复杂度较低的算法，这通常意味着这个问题在 $P$ 中。

记 $REG = \{\langle P, k\rangle | \text{ 存在某个输入 }x, \text{ midoriframe 程序 } P \text{ 会写入寄存器 } k\}$

这里的“输入”指的是指令运行到某一级时，可能在将来用到但是目前仍然未知的量，
例如对于 `lwxsel` 来说:
```verilog
address = GRF[base] + {{14{offset[15]}}, offset, 2'b00};
word = DM[address[31:2]];
mixed = word ^ GRF[rt];
if (mixed[31]) GRF[rt] <= word;
else GRF[mixed[3:0]] <= word;
```
当指令在 IF/ID 时，`GRF[base]`、`DM[address[31:2]]`、`GRF[rt]` 均是未知量。

进入 ID/EX 后，`GRF[base]` 和 `GRF[rt]` 均成为已知量，而 `DM[address[31:2]]` 依然是未知量。

### $REG$ 属于 $NP$

对于 $REG$ 来说，输入 $x$ 即为证书。

对于特定的输入 $x$，由于 midoriframe 程序 $P$ 只存在有限位宽的向量，最多含 $W$ 个二进制位，
那么每一个向量可以看成不超过 $W$ 个布尔变量。

而向量之间只支持 `+`, `-`, `*`, `/`，以及位运算这类比较简单的运算，
例如对于 `c = a + b` 来说，结果 `c` 的第 $i$ 位可以表示成 
$$
    c_i = op_i(a_0, a_1, \dots, a_i, b_0, b_1, \dots, b_n)
$$

可以根据加法器的递推式推出 $c_i$ 的表达式，因此计算一位的时间只受到 $W$ 的限制，
对于限制 $W$ 的程序来说，可以看成常数时间。

将程序的所有已知、未知量都看成若干个已知、未知的 0-1 布尔变量，
每次计算也都看成一个命题逻辑公式，
对于不存在循环求值的程序来说，整个计算流程构成了一个有向无环图，
这个图的大小是程序长度的多项式规模。
因此，对于给定程序和输入，确定每一个变量的值在多项式时间内可以完成。

而只需要求出每个写寄存器操作的目标表达式，就可以验证 $k$ 是否会被写入。

因此，$REG$ 存在一个多项式时间的验证器，所以 $REG \in NP$。

> 实际上，这个方向也说明了为什么 verilog 可以在短时间内将代码综合成电路

### $REG$ 是 $NP$ 完全的

$SAT$ 问题给定一个命题逻辑公式，判断其是否是可满足的：
$$
    SAT = \{\langle f(x_1, x_2, \dots, x_n) \rangle | f \text{ 可满足 }\}
$$

对于公式 $f(x_1, x_2, \dots, x_n)$，将它编为一条指令：
```
RD = GRF[rs]
从内存中读取 x[1], x[2], ..., x[n]
if (f(x[1], x[2], ..., x[n])) GRF[8] <= RD;
else GRF[9] <= RD;
```

显然编写程序的过程只需要这条指令长度的多项式时间就可以完成。
只需要在读取内存之前，判断 `GRF[8]` 是否属于可能写入的寄存器集合。

如果 $f$ 可满足，那么 `GRF[8]` 可能被写入；反之如果 $f$ 不可满足，那么 `GRF[8]` 就不可能被写入。

因此 $SAT \le_P REG$。由于 $SAT$ 是 $NP$ 完全的，所以 $REG$ 至少是 $NP$ 难的。

## 条件读取寄存器问题

指令没法确定的不只有目标寄存器集合，例如对于下面的指令：

`revclz rs rt imm16`

```verilog
if (imm16[0] == 1) 
    GRF[rt] <= rev(GRF[rs]);  // 比特高低位反转排列
else
    GRF[rt] <= clz(GRF[rt]);    // 计算前导零
```

以及：

`000000 rs rt rd 00000 dynmov`

```verilog
if (MEM[GRF[rs][31:2]] & 32'd1 == 0)
    GRF[rd] <= GRF[rs];
else 
    GRF[rd] <= GRF[rt];
```

两者需要读取的寄存器在不同情况下不一定相同。

对于 `revclz` 来说，需要 `GRF[rs]` 还是 `GRF[rt]` 可以通过指令编码中的 `imm16` 来判断，
由于阻塞需要在 D 级判断，所以可以认为一切在 D 级或者 D 级之前可以确定的量均是已知的常量。

例如对于指令编码(`IR`, `rs`, `rt`)、指令的地址(`pc`)，这些都是 D 级已知的常量，指令可以在执行时就做到精确阻塞。

而对于 `dynmov` 来说，需要知道 `MEM[GRF[rs][31:2]]` 的值才能确定是否依赖 `GRF[rt]`。
而 `MEM[GRF[rs][31:2]]` 的值在 IF/ID 时并不知道，这时就应该做到按最坏情况阻塞。

比较特殊的是寄存器值，在课程组计组上机最少阻塞的框架下，它是否是“D 级已知量”并没有明确规定。

我人为设定对于指令 $I$ 来说 `GRF[r]` 为 D 级已知量当且仅当 $t_I(r) = 0$。

## 多级跳转问题

课程组规定了跳转一定发生在 D 级，但是上机出现在 E 级甚至必须在 M 级才能确定是否跳转或者跳转目标的指令也是可能的。

在设计语言时，我们不妨规定所有跳转指令，无论在哪一级流水线进行跳转，都存在一个延迟槽。

### 不涉及延迟槽清空的跳转

先考虑不涉及延迟槽清空的情况。

对于普通的 `beq` 指令：

```verilog
if (GRF[rs] == GRF[rt])
    NPC = PC + 4 + {{14{offset[15]}}, offset, 2'b00};
```

我们可以认为这是一个在 D 级跳转的指令，即在 D 级确定是否跳转以及跳转的目标，在指令写入 ID/EX 的上升沿更新取指 pc。此时延迟槽指令恰好被写入 IF/ID。

那么假设存在一条在 E 级进行比较和跳转的指令 `beqe`，其 RTL 与 `beq` 相同，但是要求比较操作在 E 级完成。

当 `beqe` 处于 IF/ID 时，由于我们还不知道下一条非延迟槽指令的地址，所以不能让取指 pc 继续向后更新。但是我们知道，无论 `beqe` 是否跳转，当前取出的延迟槽指令一定会被执行。

因此在 `beqe` 写入 ID/EX 的上升沿，冻结取指 pc，并向 IF/ID 中写入 `nop`。

此时流水线的状态为：

| 位置 | IM[pc] | IF/ID | ID/EX |
| --- | --- | --- | --- |
| 指令 | `beqe` 的延迟槽 | `nop` | `beqe` |

在下一个上升沿，`beqe` 已经确定了是否跳转以及跳转的目标，
此时将延迟槽指令写入 IF/ID，同时更新取指 pc 即可。

对于必须在 M 级进行跳转的指令，例如：

`jm rs rt offset`

RTL:

```verilog
address = GRF[rs] + sign_ext(offset);
if (MEM[address[31:2]] == GRF[rt])
    NPC = target;
```

也是同理，只需要将取指 pc 再冻结一个周期。

当 `jm` 写入 EX/MEM 时，流水线的状态为：

| 位置 | IM[pc] | IF/ID | ID/EX | EX/MEM |
| --- | --- | --- | --- | --- |
| 指令 | `jm` 的延迟槽 | `nop` | `nop` | `jm` |

在下一个上升沿，延迟槽指令被写入 IF/ID，同时根据 M 级的计算结果更新取指 `pc`。

因此对于在不同流水级进行跳转的指令，
我们并不需要设计不同的跳转机制。
只需要在指令还没有确定是否跳转以及跳转目标时，
冻结取指 pc，不允许延迟槽指令进入 IF/ID 即可。

更进一步地，如果有指令出现多种判断条件进行跳转的情况，
条件的不同部分可能在不同流水级就可以确定。
为了做到最小阻塞，我们必须支持多级跳转。
例如对于指令 `bdem`：

```verilog
// D
if (cond_D)
    NPC = target_D;

// E
if (cond_E)
    NPC = target_E;

// M
if (cond_M)
    NPC = target_M;
```

这里的多个跳转操作可以认为是确定跳转目标的多个机会。

如果指令在 D 级就发生了跳转，那么就没有必要继续阻塞延迟槽指令；
如果 D 级没有发生跳转，而在 E 级仍然可能发生跳转，就继续冻结取指 pc，直到 E 级确定跳转结果。

如果 E 级仍然没有发生跳转，就继续等待 M 级的结果。

一旦某一级发生了跳转，后续流水级的跳转操作就不再生效。

因此只需要根据每一级的跳转结果，以及后续流水级是否还存在跳转操作来更新取指的阻塞信号，就可以支持一条指令在多个流水级进行跳转。

### 涉及延迟槽清空的跳转

对于 `bdemclr`：

```verilog
// D
if (cond_D)
    NPC = target_D;

// E
if (cond_E)
    NPC = target_E;
if (cond_clr_E)
    annul_delay_slot();

// M
if (cond_M)
    NPC = target_M;
```

如果按照前面的方法处理，那么当指令在 D 级发生跳转时，延迟槽指令就会被写入 IF/ID。

但是在 E 级，这条指令又有可能要求清空延迟槽，而此时延迟槽指令已经进入了流水线。

实际上我们不仅需要在确定跳转结果之前阻塞延迟槽指令，还需要在确定是否清空延迟槽之前阻塞延迟槽指令。

为了避免引入额外的流水线清空逻辑，可以在语言设计上对跳转操作做一个限制：

**在最后一个可能进行延迟槽清空操作的流水级之前，不允许出现跳转操作。**

这个限制可以由编译器在编译期进行检查。

例如对于上面的 `bdemclr`，最后一个清空延迟槽的操作出现在 E 级，因此不允许在 D 级进行跳转，但是仍然允许在 E 级和 M 级进行跳转。

如果将指令改成下面这样：

```verilog
// D
if (cond_D)
    NPC = target_D;

// E
if (cond_E)
    NPC = target_E;
if (cond_clr_E)
    annul_delay_slot();

// M
if (cond_M)
    NPC = target_M;
if (cond_clr_M)
    annul_delay_slot();
```

那么由于直到 M 级才能确定是否需要清空延迟槽，D 级和 E 级的跳转操作都是不允许的，所有的跳转操作都必须在 M 级完成。

这样，在更新取指 `pc` 的上升沿，我们一定已经知道了是否需要执行延迟槽指令。只需要根据是否清空延迟槽来决定向 IF/ID 中写入当前取出的指令还是 `nop` 即可。