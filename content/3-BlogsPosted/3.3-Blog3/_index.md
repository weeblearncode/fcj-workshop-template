---
title: "Blog 3"
date: 2026-12-25
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# AMAZON BRAKET: ACCESSING QUANTUM COMPUTING ON THE CLOUD

![Blog 3](/fcj-workshop-template/images/Blog3.jpg)

**Publication date:** December 25, 2026

**Publication platform:** AWS Study Group (Facebook Group)

**Team contribution:** I worked with my teammates to research the subject and prepare the article. Hoàng Nguyễn, one of our team members, posted the completed article on AWS Study Group.

## 1. Introduction

Quantum computing is commonly linked to specialized labs and costly equipment. However, people can begin learning about the field without purchasing a quantum computer.

Amazon Braket offers on-demand access to quantum simulators and quantum processing units (QPUs). Developers, students, and researchers can use one environment to create algorithms, run experiments, and compare their outcomes.

## 2. Overall Architecture

The main workflow can be represented as:

**Notebook or Braket SDK → Amazon Braket → Simulator or QPU → Results stored in Amazon S3**

The main components include:

- **Notebook / Braket SDK:** Where users implement code and submit computing requests.
- **Amazon Braket:** Accepts quantum tasks and dispatches them to the chosen device.
- **Simulator:** Uses classical computing resources to model quantum circuits, which is useful during early development and testing.
- **QPU:** A physical quantum processor run by an external provider.
- **Amazon S3:** Keeps task results for later review and analysis.

This setup brings circuit development, task execution, and result collection into a single workflow.

## 3. Operational Workflow

Users typically work with Amazon Braket through these stages:

1. **Create a quantum circuit:** Write the algorithm in Python with the Braket SDK.
2. **Run a local test:** Check the circuit's logic with a local simulator.
3. **Submit a quantum task:** Choose a target device and send the task through Amazon Braket.
4. **Wait for execution:** Allow time for resources to become available, especially for QPU jobs.
5. **Collect the results:** Retrieve the output from Amazon S3 and examine it.

This process gives users a chance to check their algorithms before moving to quantum hardware that requires more resources.

## 4. Device Selection: Simulator or QPU?

**Simulator:**

A simulator is useful for learning, debugging, and checking quantum algorithms, with feedback often available fairly quickly. Its compute and memory demands can rise sharply as the qubit count grows.

**QPU:**

A QPUs run circuits on physical quantum devices, so users can observe quantum noise and hardware limitations. The output may not match a simulator, and jobs can spend longer waiting in a queue. For this reason, circuits should first be checked carefully with simulators.

## 5. Practical Applications and Implementation Considerations

Amazon Braket can support education, optimization studies, computational chemistry, and material simulation. Most of these uses remain experimental, and quantum systems are not a replacement for classical computers in general-purpose work.

When planning an experiment, teams should keep several points in mind:

- Forecast QPU task costs and set budget notifications before running jobs.
- Review compliance and data-protection requirements because third-party providers operate the infrastructure that processes QPU tasks.
- Check the device catalog and current documentation for each experiment because availability and supported features can change.

## 6. Conclusion

Amazon Braket makes it possible to explore quantum computing without first paying to build dedicated hardware. Teams can start with small simulator circuits, study the output distributions, and then try physical devices to build experience as the technology develops.

## Publication

[Read the published article](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2382637115834580/?rdid=xX9qRZb0GC2zrAcl&_rdc=1&_rdr#)

## Reference

- [How Amazon Braket works - AWS Documentation](https://docs.aws.amazon.com/braket/latest/developerguide/braket-how-it-works.html)
