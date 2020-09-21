[[_TOC_]]

# Goal

The goal of using Test Driven Development, or at least some form of unit testing, is to improve the stability of our code.
Or, as is the slogan of Throw The Switch, develop *C code that doesn't suck*.

# The Tools

After some research for tools, the choice for Throw The Switch is made, as they provide a lot of free open source tools. Furthermore, they have very well put together online courses for a small fee.

## Throw The Switch

Everything about Throw The Switch can be found at: [http://www.throwtheswitch.org/](http://www.throwtheswitch.org/).

### Unity

Unity is the most important component of the testing framework. It provides the ability to create unit tests, specifically for embedded c. It is written in 100% ANSI C, and can be run both in a native environment, in a simulator, and on the actual embedded target. [More on this topic.](#unit-testing-native-vs-simulators-vs-on-target)

### CMock

Embedded C and hardware are often closely linked, making code unit testing often difficult. CMock aims to fix this problem by automatically generating Mocks and Stubs from header files. This allows us to Mock hardware functions by specifying which functions the tests are expected to be called, with which arguments as well as what they can, should or should not return. Furthermore, some hardware functions can be set to be ignored, if they are not important for the tests.

### CException

CException is an exception handling tool in C. It allows us to use the well known Try{...} Catch{...} workflow.

### Ceedling

Ceelding is a build system for C projects in general, based on Ruby's Rake system. This Rake system is based on the GNU Make system with some useful extras. In this framework, Ceedling is used to pull together CMock, Unity and CException. This significantly simplifies the testing process.

### Docker Image

The developers of Throw The Switch provide a all-in-one dev environment that includes each of the above tools, plus gcc, ready to run in the form of a [docker image](https://hub.docker.com/r/throwtheswitch/madsciencelab).

# Online Courses

To get familiar with the concepts and tools of unit testing embedded C, two online courses are provided.

## Course 1: Unit Testing & Other Embedded Software Catalysts

The first course is mainly an introductory course, focused on:

* Developing Embedded Software in C.
* State-based Unit Testing.
* Test Driven Development.
* Sharpening your Coding skills and your Architecture skills with test-first design.
* Using Free Tools like Unity.

[source](https://www.udemy.com/course/unit-testing-and-other-embedded-software-catalysts/?couponCode=SURLY-MAY)

## Course 2: Interaction Tests, Mocks, & Refactoring in Embedded Software

The next course focuses more on developing an actual embedded software project from scratch using TDD:

* Developing An Actual Embedded Software Project From Scratch in C.
(In fact, this entire course is one large real-world project)
* Interaction-Based Testing.
* Mocks and Stubs and how they accelerate Testing.
* Using Free Tools like CMock and Ceedling (the build environment is also freely available).
* Testing Those Hard-To-Reach Places.

[source](https://www.udemy.com/course/interaction-tests-mocks-and-refactoring-in-embedded-c/?couponCode=SURLY-MAY)

# Unit testing: native vs simulators vs on target

## Simulators

Positive: 

* Same compiler as the release code
* Full control over registers and peripherals

Negative:

* Can be slow to execute tests
* Hard to set up

## Native

Positive:

* Full test control over all registers and peripherals
* Faster builds
* Faster test execution
* **Promotes portable C**

Negative:

* Requires two toolchains (test & release)
* Might require small tweaks to source code for release compiler specific features
* Upfront time investment for creating flexible register set

## On Target

No full control over registers, hard to test every edge case on the target.

On the contrary, system testing is very important and should be done by flashing binaries on actual targets.

## Conclusion

Native is the optimal choice, because it promotes portable c, is easy to control all registers, mock peripherals and 
 the general ease of quickly running every test after changes.

[source](http://www.throwtheswitch.org/build/which)

# Integration in the octa-stack

## Testing Tools

All of the testing tools are placed in the **testing** folder in the parent directory of the octa-stack.
The main configuration file (used by Ceedling) is the *project.yml* file.

## Docker Image

For running the tests, the docker image of ThrowTheSwitch is used. A start_docker.sh script is provided in the testing folder, to start the container and allowing the user to access it.
A simple *ceedling test:all* command will run every unit test and show the results.

## Unit tests

Unit tests should be put next to the source code in a test folder, and the test file should start with test_$filenametotest.c, for example test_dns.c. The folder structure is shown in the figure below.

![test_folder](uploads/65f3919600a86371b416cced5d77a69c/test_folder.png)

## Feedback

First and foremost, Ceedling gives an overall test summary showing TESTED, PASSED, FAILED and IGNORED tests.

```
--------------------
OVERALL TEST SUMMARY
--------------------
TESTED:  28
PASSED:  28
FAILED:   0
IGNORED:  0

```

A neat feature of ceedling is that it will also show printed outputs from during the tests.
Everytime a *printf()* function is called, it's output will be shown as test output in the terminal.

## STM32 Cube HAL Library Mocking

Mocking the STM32 Cube HAL Library is not really straightforward. Simply including a *mock_platform.h* or *mock_stm32l4xx_hal_uart.h* does not work properly.

The solution to this is to create helper files, for example when we want to mock the uart library as we will often do, we need 2 helper files:

help_stm32l4xx_hal_uart.c, which simply includes the helper header file:
```
#include "help_stm32l4xx_hal_uart.h"
```

help_stm32l4xx_hal_uart.h, including the STM32 Cube HAL header file, and function prototypes of the functions we want to mock:
```
#include "stm32l4xx_hal.h"

HAL_StatusTypeDef HAL_UART_Receive(UART_HandleTypeDef *huart, uint8_t *pData, uint16_t Size, uint32_t Timeout);
HAL_StatusTypeDef HAL_UART_AbortReceive(UART_HandleTypeDef *huart);
```

In our test file, we include this *help_stm32l4xx_hal_uart.h* file. This allows us to use several functions to mock the UART peripheral, of which some examples are shown below:

```c
void test_ROD_getData_should_return_ROD_OK_OnParsingSuccessfullyAfterFailingFirst(void)
{
     //fail ROD_MAX_RETRIES-1
    for(uint8_t i=0; i<ROD_MAX_RETRIES-1;i++)
    {
        HAL_UART_AbortReceive_ExpectAndReturn(_uart, HAL_OK);
        HAL_UART_Receive_ExpectAndReturn(_uart, &_buff[0], ROD_MAX_MESSAGE_SIZE, 1500, HAL_OK);
        //invalid data
        HAL_UART_Receive_ReturnArrayThruPtr_pData("askdjhfasdlkfhalskjdhfakljsdhfaklsjdhf,", 100);
    }
    
    //success final time
    HAL_UART_AbortReceive_ExpectAndReturn(_uart, HAL_OK);
    HAL_UART_Receive_ExpectAndReturn(_uart, &_buff[0], ROD_MAX_MESSAGE_SIZE, 1500, HAL_OK);
    //valid data without error data
    HAL_UART_Receive_ReturnArrayThruPtr_pData("#,123,0,0,0,-704832,-952630,-929064,1083,", 100);
    
    TEST_ASSERT_EQUAL(ROD_getData(&testRODData), ROD_OK);
}
```
# Gitlab Integration

TODO

