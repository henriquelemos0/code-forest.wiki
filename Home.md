Welcome to the code-forest wiki!

***
How to install

1. Close Eclipse if it is open.

2. Download this file [br.usp.each.saeg.code.forest.ui_1.0.0.201407311103.jar](https://github.com/henriquelemos0/code-forest/releases/download/untagged-66edcfbc47261982b211/br.usp.each.saeg.code.forest.ui_1.0.0.201407311103.jar)

3. Paste it into {workspace}\\.metadata\\.plugins\org.eclipse.pde.core\install\plugins\
(create the last two folders if they do not exist)

4. Installation completed! Open Eclipse!


***
What else do I need to run the CodeForest?


1. The [jacocoagent.jar](https://github.com/henriquelemos0/code-forest/releases/download/1.0/jacocoagent.jar) file. Default: \[projectDir\]\jacocoagent.jar

2. The [jaguar.jar](https://github.com/henriquelemos0/jaguar/releases/download/jaguar-0.0.5/jaguar.jar) file. Default: \[projectDir\]\jaguar.jar

3. A folder containing the compiled classes. Default: \[project\]\target\classes

4. A folder containing the compiled tests. Default: \[roject.dir\]\target\test-classes

***
What if they are somewhere else?

If one of the previous files (jacocoagent.jar and jaguar.jar) and folders (classes and test-classes) are not in the default location you need to specify them in a file named **codeforest.properties** .
This file MUST be in the root of the project and follow this pattern.

Example:

**jacoco.agent.jar**=C:\\Users\\youruser\\yourproject\\jacocoagent.jar

**jaguar.jar**=C:\\Users\\youruser\\yourproject\\jaguar.jar

**compiled.tests.dir**=C:\\Users\\youruser\\yourproject\\target\\test-classes

**compiled.classes.dir**=C:\\Users\\youruser\\yourproject\\target\\classes

**project.dir**=C:\\Users\\youruser\\yourproject

**heuristic**=Tarantula

***
What about the Heuristic?

The default Heuristic is Tarantula.
If you want to change that, use the **codeforest.properties** file.
Choose one these [heuristics](https://github.com/henriquelemos0/jaguar/tree/master/src/main/java/br/usp/each/saeg/jaguar/heuristic/impl).

Example:

**heuristic**=DRT

OBS.: It is Case Sensitive