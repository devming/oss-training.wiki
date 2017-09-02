Welcome to the oss-training wiki!
# Tensorflow

분야 및 한줄 정의: Deep Learning Framework.

사용 언어: Python

# TensorFlow가 실행되는 과정
1. Build graph using TensorFlow operations - Tensorflow 연산자를 사용해서 그래프를 Build한다.
2. feed data and run graph(operation) - 데이터를 주고 세선을 실행시킨다.(1번에서 생성한 그래프를 실행시킨다.)
3. update variables in the graph(and return values) - 그래프의 변수들을 갱신한다.

# Hello World Tutorial 
```python
import tensorflow as tf
# Create a constant op
# This op is added as a node to the default graph
hello = tf.constant("Hello, Tensorflow!")

# create a TF session
sess = tf.Session()

# run the op and get result
print(sess.run(hello))
```
