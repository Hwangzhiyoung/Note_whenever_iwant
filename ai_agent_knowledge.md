### ai agent knowledge

名词解释：
LLM: 大语言模型，一句话说明白就是根据你提供的上下文，让它来预测接下来最合理的文字是什么，是ai的大脑，谨记两个特点上下文窗口有限，装不了太多的信息；它是无状态的，没有记忆所以需要人为的将历史记录塞给它
prompt: 提示词，输入给llm的信息。（定义好system prompt和user prompt）, 怎么写好prompt？核心原则？
*agent: LLM（大脑） + tool（工具） + 记忆（短期记忆-一个对话窗口下的历史信息/长期记忆-需要从外部数据库检索出内容） + 循环执行
tool: Search / 查天气 / 查新闻动态 这些都需要借助外部获取消息源，name + describtion + parameters
function calling: agent和llm之间的约定协议，约定llm需要用到什么tool工具，传什么参数，然后将返回的数据作为prompt再次喂入给llm，其实就是为了约束llm用标准化格式告诉agent指定tool然后拿到相应的结果
MCP: agent和tool工具的协议，每个llm调用tool工具的方式都有些小差别，而MCP协议把它兼容了，所以就不需要考虑这个问题
Skills: prompt + MCP server/ tool工具，写一个流程让agent能顺序执行流程里的1234内容
*RAG: 不把全部内容塞入到上下文窗口，而是按需检索最相关的片段放入prompt其中。llm上下文窗口大小有限，所以需要RAG（根本原因）；llm里的知识会过期，所以需要RAG作为新的判断条件去矫正（核心原因）
向量数据库：在海量向量中，毫秒级别找到最相似的top-k条



agent的核心流程
def run_agent(user_prompts):
	messages:= {role: system, content: system_prompt,
				role: user, content: user_prompts}
	
	while(True):
		// 输入prompt去调用llm获取结果
		llm_results:= llm_call(messages)
		
		// 判断回答是否结束
		if llm_results.is_finished:
			return llm_results.content
		
		// 没有就调用llm所问到需要调用的工具
		tool_results:= tool_call(tool_name, tool_argc)
		
		// 将调用工具返回的结果添加到prompt中
		messages.append({role: tool, content: tool_results)

在这基础上加上错误处理，最大轮数限制，日志记录，人工审核,etc

RAG的两大阶段：
离线阶段：
目标：把私有数据，处理成大模型能快速检索的格式，存进向量数据库
1）读取知识库的内容（读取pdf,html,txt,etc）
2) 文本切块 - 分割成有语义的文本小块
3） Embedding模型将文本小块转化为数字向量
4） 将向量和文本块索引存入高速向量数据库，以便检索
在线阶段：
目标：将问题向量化然后在离线阶段的向量数据库做语义搜索，把相关文档，片段检索出来，作为prompt输入给LLM
1）问题向量化 - 用户输入文本问题，使用Embedding模型将其转换为语义向量
2) 语义搜索 - 问题向量和 向量数据库中的向量 做相似度计算，召回最相关的片段
3）将检索到的相关文档/片段与原问题结合，形成新的prompt
4）送入到LLM