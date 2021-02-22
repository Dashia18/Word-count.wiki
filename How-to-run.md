*Welcome to the Word-count wiki!

0. Compile a JAR for application through Inteliji Idea
* build with SBT
* create configuration> Template>SBT task> name:Package Spark Project> Tasks:package
* run
1. Run master in Standalone mode
`spark-class org.apache.spark.deploy.master.Master`

2. Find in logs those rows****
 URL of Master node ****
`Master: Starting Spark master at spark://***.***.**.***:7077`
 URL of Web UI, where you can find information about Workers, Drivers and Application
`MasterWebUI: Bound MasterWebUI to 0.0.0.0, and started at http://********.*****.***.com:8080`

3. Run workers
`spark-class org.apache.spark.deploy.worker.Worker --cores 2 --memory 2g spark://***.***.**.***:7077`

4. Submit Spark Driver
`spark-submit --master spark://***.***.**.***:7077 --deploy-mode cluster --class com.epam.sample.spark.WordCount C:\...\...\...\spark\HelloSpark\target\scala-2.11\hellospark_2.11-0.1.jar C:\...\...\...\spark\data\far_away.txt C:\...\...\...\spark\data\far_away.stat`
