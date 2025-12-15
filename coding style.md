# SystemVerilog RTL 编码规范

这是一个结合了**现代高可靠性设计理念（Source 1）与严谨工程化落地细节（Source 2）**的完整 SystemVerilog RTL 编码规范。
这份规范旨在消除“仿真-综合不一致”风险，确保代码的确定性与可维护性。

## 1. 总则 (General Principles)

- **核心标准**：采用 SystemVerilog-2012 可综合子集。
- **设计哲学**：
  - **确定性 (Determinism)**：严禁任何形式的 X 态（未知态）传播设计。
  - **结构化 (Structured)**：使用 struct 和 enum 提高抽象层级，禁止使用 interface。
  - **RTL 即文档**：代码必须具备自解释性，命名需体现数据流向。

## 2. 文件与工程结构 (File & Project)

### 2.1 文件命名

- **规则**：文件名必须与模块名（module name）完全一致。
- **层级命名**：采用扁平化但带层级前缀的命名方式，便于在网表中定位。
  - 顶层：`<TOP_NAME>.v` (全大写)
  - 子系统：`<Top>_<Subsystem>.v`
  - 叶子模块：`<Top>_<Subsystem>_<Module>.v`

### 2.2 格式要求

- **缩进**：严禁使用 Tab，必须使用 2 个空格。
- **行宽**：单行不超过 138 字符。
- **字符集**：仅允许 ASCII，严禁使用中文（注释建议全英）。

### 2.3 宏定义 (Macro)

- **作用域控制**：模块内部定义的宏，必须在文件末尾使用 `undef` 清除，防止污染编译顺序靠后的文件。

```verilog
`define LOC_PARAM 32'd10
module xxx (...);
endmodule
`undef LOC_PARAM // 必须清除
```

## 3. 命名规范 (Naming Convention)

采用 Snake Case（全小写，下划线分隔）。

### 3.1 关键信号后缀 (强制) [cite: 3-8]

| 后缀 | 含义 | 示例 | 备注 |
|------|------|------|------|
| _i   | 输入端口 | clk_i, data_i |      |
| _o   | 输出端口 | ready_o |      |
| _io  | 双向端口 | gpio_io | 仅限顶层 Pad |
| _ni  | 低电平有效输入 | rst_ni | 专用于复位 |
| _q   | 寄存器输出 | state_q | 当前状态 (Current) |
| _d   | 寄存器输入 | state_d | 下一状态 (Next) |
| _t   | 类型定义 | cfg_req_t | typedef struct/enum |
| _p   | 参数 | Depth_p | Parameter (可选) |

### 3.2 顶层互连命名 (a2b 规则)

[cite_start]为方便后端物理设计（PD）和网表调试，模块间连线必须体现数据流向。

- **格式**：`<source_module>2<dest_module>_<signal_name>`
- **示例**：
  - cpu2ram_addr (CPU 发往 RAM 的地址)
  - isp2all_vsync (ISP 发往所有模块的同步信号)

## 4. 数据类型与语法 (Data Types & Syntax)

### 4.1 逻辑类型

- **logic**：所有单驱动信号（端口、寄存器、内部线网）统一使用 logic [cite: 1, 10-14]。
  - **优势**：编译器会自动检查多驱动冲突。
- [cite_start]**wire**：仅用于多驱动信号（如三态总线 inout）。

### 4.2 结构体 (Struct) - 替代 Interface

- **规则**：必须使用 `typedef struct packed`。严禁使用非合并（unpacked）结构体或 interface。
- **代码示例**：

```verilog
// 定义在 package 中
typedef struct packed {
    logic [31:0] addr;
    logic [3:0]  id;
    logic        valid;
} mem_req_t; // 总位宽确定，无编译器填充(padding)

// 模块端口使用
module memory (
    input  logic     clk_i,
    input  mem_req_t req_i, // 结构体作为端口
    output logic     ready_o
);
```

### 4.3 枚举 (Enum)

- **规则**：定义状态机或操作码时，必须显式指定基础类型和位宽 [cite: 17-18]。
- **禁止**：不要手动赋值（如 IDLE=2'b00），除非是协议强制要求的固定值。

```verilog
// Good: 明确 2-bit
typedef enum logic [1:0] { IDLE, RUN, ERROR } state_e;

// Bad: 位宽不明，易浪费面积
typedef enum { IDLE, RUN } state_bad_e;
```

### 4.4 数组

- 允许使用 packed array（如 `logic [3:0][7:0] bytes`）。
- [cite_start]严禁使用动态数组（dynamic array）、队列（queue）等验证用语法。

## 5. 组合逻辑设计 (Combinational Logic)

### 5.1 代码块规范

- **关键字**：必须使用 `always_comb`。严禁使用 `always @(*)`。
- **赋值**：必须使用阻塞赋值 (=)。

### 5.2 防止 Latch (默认赋值原则)

为了 100% 消除 Latch 风险，必须在 `always_comb` 顶部对所有左值进行默认赋值 [cite: 19-23]。

- **代码示例**：

```verilog
always_comb begin
  // 1. 默认赋值 (Golden Rule)
  data_o   = '0;    // 默认输出 0
  state_d  = state_q; // 默认保持状态
  error_o  = 1'b0;

  // 2. 逻辑处理 (覆盖默认值)
  case (state_q)
    IDLE: begin
      if (start_i) state_d = RUN;
    end
    RUN: begin
      data_o = calc_result; // 仅在此覆盖 data_o
    end
    // default分支必须有，且赋确定值
    default: state_d = IDLE;
  endcase
end
```

### 5.3 优先级与括号

- [cite_start]混合运算符（&, |, +）必须使用括号明确优先级。
  - `assign z = (a & b) | c; // Good`

## 6. 时序逻辑设计 (Sequential Logic)

### 6.1 代码块规范

- **关键字**：必须使用 `always_ff`。
- **赋值**：必须使用非阻塞赋值 (<=)。

### 6.2 复位策略

- **类型**：异步、低电平有效。
- **信号名**：rst_ni。
- **代码示例**：

```verilog
always_ff @(posedge clk_i or negedge rst_ni) begin
  if (!rst_ni) begin
    cnt_q <= '0;        // 必须赋确定值
  end else begin
    cnt_q <= cnt_d;
  end
end
```

### 6.3 寄存器复位选择

- **控制路径**（FSM、Valid、Enable）：必须带复位。
- **数据路径**（Data Bus）：允许不带复位（Non-reset FF）以节省面积，但必须保证“先写后读”。

### 6.4 时钟门控 (Clock Gating)

- **禁止手动门控**：严禁写 `assign gclk = clk & en;`。
- **推断式门控**：通过 `if (enable)` 结构让综合工具自动插入 ICG 单元。建议对 >4 bit 的寄存器组使用。

## 7. 禁忌项 (Prohibitions - Don't Do)

- **严禁显式 X 态赋值**：
  - 禁止 `data = 'x;` 或 `case default: data = 'x;`。
  - **理由**：X 态在仿真和综合中行为不一致（X-Optimism），极易掩盖 Bug。
- **严禁 Interface**：
  - **理由**：在 ECO 和网表调试时是黑盒，工具兼容性差。使用 `struct packed` 替代。
- **严禁 Casex**：
  - **理由**：casex 将 X 和 Z 视为通配符，会掩盖逻辑错误。仅允许使用 case 或 casez（用于优先级译码）。
- **严禁内部时钟分频**：
  - 禁止在模块内部通过逻辑产生时钟，必须使用时钟使能（Clock Enable）或独立的时钟生成模块。
- **端口映射严禁位置关联**：
  - 实例化必须使用 `.port(signal)` 的显式映射。

## 8. 标准 FSM 代码模板 (附录)

```verilog
// 1. 定义状态 (指定位宽)
typedef enum logic [1:0] {
  ST_IDLE = 2'b00,
  ST_RUN  = 2'b01,
  ST_DONE = 2'b10
} state_e;

module ctrl_fsm (
  input  logic       clk_i,
  input  logic       rst_ni,
  input  logic       start_i,
  output logic       ready_o,
  output logic [7:0] data_o
);

  // 2. 状态定义 (_q: 寄存器, _d: 组合逻辑)
  state_e state_q, state_d;

  // 3. 时序逻辑 (状态寄存器)
  always_ff @(posedge clk_i or negedge rst_ni) begin
    if (!rst_ni) begin
      state_q <= ST_IDLE; // 复位到确定状态
    end else begin
      state_q <= state_d;
    end
  end

  // 4. 组合逻辑 (次态与输出)
  always_comb begin
    // [关键] 默认赋值，防止 Latch
    state_d = state_q;
    ready_o = 1'b0;
    data_o  = '0;

    case (state_q)
      ST_IDLE: begin
        ready_o = 1'b1;
        if (start_i) state_d = ST_RUN;
      end

      ST_RUN: begin
        // 业务逻辑...
        state_d = ST_DONE;
      end

      ST_DONE: begin
        data_o  = 8'hFF;
        state_d = ST_IDLE;
      end

      // [关键] Default 必须赋值确定值，严禁 'x
      default: state_d = ST_IDLE;
    endcase
  end

endmodule
