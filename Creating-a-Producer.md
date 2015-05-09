# How to create producer using simple-kafka
To create a kafka producer using simple-kafka is a much easier process, all we need to do is.
<code>
* **KafakaProducerService kafkaPropducerService = ProducerFactory.getProducerService();**
* **Producer< String > producer = kafkaPropducerService.getProducer();** 
</code>

In above example we are creating a producer that can send String data based on default configuration as specified by user on jar creation.

## KafakaProducerService
KafakaProducerService provides services through which we can create a custom producer based on our need as well as we can also send data of any type given we have its encoder and decoder class with us.

###KafakaProducerService API Info
We have good documentation in our code through which we can easily understand this API as well as anyone can also expand this API as per need.

###KafakaProducerService API Methods to create kafka Producer
1. **Producer< String  > getProducer()** :: creates a kafka producer to send String data to kafka cluster.Producer is configured with the default configuration specified in properties file.
2. **List< Producer< String > > getProducers(int numOfProducer)** :: Provides a list kafka producer to send String data to kafka cluster.Producer is configured with the default configuration specified in properties file.
3. **< T > Producer< T > getProducer(Class< ? extends Encoder< T > > clazz)** :: Creates a kafka producer to send data of Type T to kafka cluster.Producer is configured with the default configuration specified in properties file.
4. **< T > List< Producer< T > > getProducers(int numOfProducer, Class< ? extends Encoder< T > > clazz)** :: Provides a list kafka producer to send data of Type T to kafka cluster.Producer is configured with the default configuration specified in properties file.
5. **Producer< String > getProducer(Properties producerProps)** :: Creates a kafka producer to send String data to kafka cluster.Producer is configured with given according to properties file of argument. If the required fields are not given in argument properties then remaning properties will be configured from default properties files.
6. **List< Producer< String > > getProducers(int numOfProducer, Properties producerProps)** :: Provides a list kafka producer to send String data to kafka cluster.Producer is configured with given according to properties file of parameter. If the required fields are not given in argument properties then remaining properties will be configured from default properties files.
7. **< T > Producer< T > getProducer(Properties producerProps, Class< ? extends Encoder< T > > clazz)** :: Created a kafka producer to send data of Type T to kafka cluster.Producer is configured with given according to properties file of argument. If the required fields are not given in argument properties then remaining properties will be configured from default properties files.
8. **< T > List<Producer< T > > getProducers(int numOfProducer, Properties producerProps, Class< ? extends Encoder< T > > clazz)** :: Provides a list kafka producer to send data of Type T to kafka argument. If the required fields are not given in argument properties then remaining properties will be configured from default properties files.