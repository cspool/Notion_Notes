# Verilog常见Bug和注意事项

- 控制器的地址生成，我很少使用乘法、除法，因为担心综合时的时序出问题。这有些本末倒置，应该优先仿真通过（并且具备较高的通用性），然后在考虑综合优化资源、时序。
    - 即先设计实现通用性高且没有错误的版本，之后再进行性能和通用性的权衡。
- 大尺寸张量、长时间仿真测试时，需要将写入文件中的数据加入更多辅助定位信息，比如中间计算结果。
- 不同模块的协作**不能施加强的时序约定**，而应采取握手实现同步。比如DDR和片上控制器。
    - 信号分为持续拉高的信号和脉冲信号。
    - 脉冲信号用于启动或触发、终结信号中（en、rst、fin等），常用于同步时钟的握手。脉冲信号**不应对其持续时间增加过多约定，触发后接收方应屏蔽后续触发，直到需要时再次接收。**
    - 持续拉高的信号表示维持某个状态，常用于异步时钟的握手。
- 模块之间的同步类信号不直接参与模块内的信号计算，一般只用于同步控制（启动、暂停、结束等），模块间应约定好该同步信号的行为，进行同步。
    - 当模块交互更加繁杂，这种行为约定也尽量减弱，最好在内部通过寄存器承接该值。进行后续控制。
- 写tb的时候，reg型变量的always中的非阻塞赋值（类似于同步信号，可综合，贴近真实的寄存器行为）和在initial块中对其基于延迟的阻塞赋值（类似于异步信号，便于测试）。
    - 两种赋值的仿真行为有差异。如果在时序逻辑仿真中使用initial中阻塞赋值，寄存器数值跳变的行为，和使用非阻塞赋值的行为不同。
    - 在仿真时序逻辑中，推荐尽量使用always块内变化值（规范的同步信号跳变），或者initial块中保持上升沿前后变量值不改变（完全的异步信号跳变）。
- vivado中的自动化测试脚本：
    
    ```python
    set start_layer 1
    set end_layer 4
    # 基础目录路径
    set base_path "C:/Users/wh/Desktop/fpga-yolo/quan_yolov5-main/stats"
    # 循环执行仿真
    for {set i $start_layer} {$i <= $end_layer} {incr i} {
    puts "\n=== Starting simulation for layer$i ==="
    # 设置BASE_DIR参数
    set_property generic "BASE_DIR=\"$base_path/layer$i/\"" [get_filesets sim_1]
    # 更新编译顺序
    update_compile_order -fileset sim_1
    # 运行仿真
    launch_simulation
    # 等待仿真完成（由testbench中的$finish控制）
    run -all
    # 关闭仿真
    close_sim
    puts "=== Completed simulation for layer$i ===\n"
    
    }
    # 完成后关闭项目
    # close_project
    ```
    
- 由于涉及DDR的读写，其接口比较复杂且仿真时间较慢，将设计和开发分拆到两个部分：内部逻辑和DDR相关的读写控制。因此片上逻辑的验证写一个tb，与DDR交互的验证写一个tb。
    - 片上逻辑的功能验证
        - 仿真时，将DDR接口简化成片上的超大Buffer（用reg型内存实现），将DDR看成最外层缓存，来进行仿真，验证片上逻辑的正确性。
        - 综合实现时使用VIO来模拟DDR的接口，注意保证完整的数据流和控制流，以免综合实现过程认为部分模块无用，从而优化掉。之后进行时序和资源的优化。
    - 片上逻辑与DDR的交互验证
        - 仿真时，使用官方提供的DDR使用案例（ddr3+mig，ddr3是DDR支持的传输协议，mig是对协议进行包装和简化的IP），验证简单交互逻辑的正确性。
        - 结合片上逻辑，进行DDR接口的修改和对齐，验证DDR和片上逻辑的交互逻辑的正确性。其中对DDR进行初始化需要增加内部逻辑进行仿真时写入。
        - 综合实现时，需要添加ila的IP进行所捕捉/探针（probe）信号的监控，便于在开发板上运行时验证功能。
- 作架构设计或者模块划分时，需要理清楚模块间的耦合和依赖关系，不过分解耦，也不过分依赖。
- 计算模块最好提前综合优化，并行度高很容易出现timing问题和资源问题，一般先实现并优化低并行度的原型版本，之后再扩展到更高并行度的版本的实现。
- 加载、存储、计算等过程的控制过程应该交给编译生成的指令完成，这样硬件有更好的通用性，更低的复杂度和更高的性能。
- 对于高并行度的模块设计、LUT很容易成为资源的瓶颈，因为并行度越高越需要流水设计，则越需要LUT来补充逻辑。
- 延迟的性能分析（比如IO速率可能限制有效的计算并行度），可以帮助进行资源和性能的权衡，即将IO速率加入到设计的数据流中，并优化资源和并行度。
    - 比如虽然能同时产生8组（8个核）结果，但每次只能传输一组最终结果。
    - 因此可以将后续的计算和传输进行流水覆盖，8组sum的计算延迟远大于8组结果的传输延迟，但8组结果的传输延迟和8组最终结果（基于sum的后续运算）的计算延迟基本相同，因此最终结果的计算并行度可以设置为1（组）.
- 控制器的状态机，控制信号的非阻塞赋值不要和使能信号混用，即便逻辑正确，这样的代码可读性和扩展性不足。

# 常见Bug

- 预设里计算核心定义的数据类型和支持的计算范围，和实际需求定义的数据类型和计算范围不符合，导致部分计算溢出，bug定位困难。
- 设置地址的位宽余量时，在使用时需要做选择，否则综合时会被优化。如无法确定，可预设较大位宽。
- 控制器的地址、中间结果的寄存器统一用32位，以避免测试情况的数值范围和预设情况不符合，引入额外的计算偏差。
- 增量编译下，综合无误，但存在与IP（如DDR）时序问题，可能导致实现时部分模块丢失，因为增量编译下，与IP的时序不影响内部自定义模块的综合，但实现时包含所有模块和IP，违背时序就会导致相关模块无法实现，其连接的一系列模块也会丢失。
- 部分IP(如MIG)综合时,可能使用cache中的综合结果,但之前生成的cache中的综合结果和目前设置产生的综合结果可能不一致,引入反直觉的bug.
    
    1.清空IP缓存区数据：在Tcl Console窗口中输入“config_ip_cache ‑clear_output_repo”，此时工程中IP缓存数据被清除；
    2.禁用IP缓存：在Tcl Console窗口中输入“config_ip_cache ‑disable_cache”；
    
    如果上述设置无效，可以删除当前有问题的综合和实现的工作项，重新创造一个工作项进行综合和实现。
    
- 官方IP在仿真时会出现功能错误，因为这些IP可能需要一些时间周期进行复位，这种情况可以增加复位时间，延后测试功能的开启时间。
- 算术右移的BUG:一般认为“>>>”在Verilog里是算术右移指令，但实操中发现它有时会在右移时仍然补零，即使符号位为1。
    - 这是因为“>>>”会**先判断这个操作数是否有符号数**。**如果是无符号数，则补零，是有符号数，才会补符号位。**而一般使用的reg operand; 这种变量定义法默认所定义的变量为无符号数，因此只补零。因此信号定义时使用signed修饰，来进行算术移位。
    - 特例1：隐式类型转换
        
        ```verilog
        module test(
            input wire [31:0] in,
            input wire [4:0] shift_amount,
            input wire signext,
            output wire [31:0] out
        );
        
        assign out = signext ? ($signed(in) >>> shift_amount) :(in >> shift_amount);
        endmodule
        ```
        
        问题出在?:运算符。在二选一时如果有一路是[unsigned](https://zhida.zhihu.com/search?content_id=651828988&content_type=Answer&match_order=1&q=unsigned&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3NDc0OTc5MzQsInEiOiJ1bnNpZ25lZCIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjY1MTgyODk4OCwiY29udGVudF90eXBlIjoiQW5zd2VyIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.IDpmrcwqRG-wRAUp_oNssQq2Xlompwg6sw5K84lHbCA&zhida_source=entity)类型，就会把另一路也转化为unsigned。
        
    - 特例2：Vector nets and registers are treated as unsigned quantities.向量默认无符号。
        
        ```verilog
        input **signed** [product_add_bias_vector_width - 1:0] product_add_bias_vector;
        genvar i;
          generate
              assign scale_vector_val[i*(add_bias_width)+:(add_bias_width)] =  //
        				product_add_bias_vector[(i)*(add_bias_width)+:(add_bias_width)] >>> 3; //invalid
          endgenerate
        ```
        
        **signed声明只针对向量product_add_bias_vector整个作为操作数时，用其符号补位。但是当对其截取子向量时，默认是无符号（$signed函数增加也无效）。**
        
- signed类型的数若和无符号数进行运算，则一律按无符号数进行运算；
- 运算结果是否为有符号数，与是否将运算结果定义为了有符号数无关；