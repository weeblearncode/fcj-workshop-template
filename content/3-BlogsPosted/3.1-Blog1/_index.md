---
title: "Blog 1"
date: 2026-12-25
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# AWS FAULT INJECTION SERVICE: ENHANCING SYSTEM RESILIENCE THROUGH CONTROLLED CHAOS ENGINEERING

![Blog 1](/fcj-workshop-template/images/Blog1.jpg)

**Publication date:** December 25, 2026

**Publication platform:** AWS Study Group (Facebook Group)

**Team contribution:** I worked with my teammates to research the topic and prepare the article. Hoàng Nguyễn, one of our team members, shared the finished post on AWS Study Group.

## 1. Introduction

In a distributed system, events such as an instance outage, reduced network capacity, or higher database latency can harm the user experience and interrupt service availability.

Conventional functional tests check that an application follows its business logic, but they may not reveal how the infrastructure and application behave during a failure.

AWS Fault Injection Service (AWS FIS) is a managed service for running fault-injection experiments against AWS workloads. It supports Chaos Engineering, which introduces bounded, deliberate disruptions to uncover architectural weaknesses before users experience them.

## 2. Overall Architecture

An AWS FIS experiment commonly uses these components:

- **Experiment Template:** Defines the experiment's actions, target resources, and stop conditions.
- **AWS Fault Injection Service:** Coordinates and runs the chosen disruption scenario.
- **Target resources:** The AWS resources included in an experiment, for example Amazon EC2 instances.
- **AWS Identity and Access Management (IAM) Role:** Grants AWS FIS the access it needs to run the experiment; permissions should be limited to the minimum required.
- **Amazon CloudWatch:** Captures metrics and tracks system behavior while the experiment runs. CloudWatch alarms can also serve as stop conditions.

The general workflow is:

**Experiment Template → AWS FIS → Target Resources → Amazon CloudWatch Monitoring**

With this setup, a team can trigger a bounded failure scenario and watch how the system reacts.

## 3. Experiment Workflow

A simple AWS FIS experiment can follow this sequence:

1. **Establish the steady state:** Describe normal system operation and choose metrics to watch, such as latency and error rate.
2. **Set a hypothesis:** State the behavior the system is expected to maintain; for instance, the application should remain reachable after an EC2 instance is stopped.
3. **Set up an experiment template:** Specify the actions, target resources, and conditions that will stop the run.
4. **Execute and observe:** Start the experiment and track system metrics with tools such as Amazon CloudWatch.
5. **Review the outcome:** Compare observed behavior with the hypothesis, locate weaknesses, and make changes before another run.

This sequence helps teams determine whether the system can continue to provide the expected service during disruptions.

## 4. Choosing the Experiment Environment: Test or Production?

Selecting a suitable environment is a key part of planning a fault-injection experiment.

### Test, Staging, or QA Environment

Starting outside production is usually safer because it lowers the chance of impacting actual users.

It can be used to:

- Learn how AWS FIS and its experiment settings work.
- Check that experiment templates and CloudWatch alarms behave as intended.
- Find possible problems before running experiments in production.

Test environments can differ from production in size, workload, and traffic. As a result, their findings may not fully match production behavior.

### Production Environment

Experiments in production show how the system behaves with real workloads and user traffic.

They should only take place once safeguards are in place, such as:

- Reliable monitoring and alerting.
- Appropriate rollback and recovery procedures.
- Approval and coordination with relevant stakeholders.
- A low-traffic experiment window and an on-call response team.

The team should choose an environment based on the experiment goal and its ability to manage the associated risks.

## 5. Practical Applications and Implementation Considerations

AWS FIS can be used to explore resilience in scenarios such as:

- Checking that Auto Scaling reacts as expected when an instance is unavailable.
- Measuring how long database failover takes.
- Confirming that monitoring alarms fire promptly under abnormal conditions.
- Rehearsing incident-response steps using controlled disruptions.

Safety measures to consider during an experiment include:

- Where appropriate, set CloudWatch alarms as stop conditions.
- Limit the blast radius by including only the resources needed for the test.
- Use resource tags to select the intended targets accurately.
- Retain experiment reports and observations for later review.
- Plan recovery ahead of time. Stopping an AWS FIS experiment may not return every affected resource to its former state, so a manual or automated recovery step could still be necessary.

These practices keep experiments bounded and help prevent unintended effects.

## 6. Conclusion

AWS Fault Injection Service offers a practical way to assess resilience before an incident occurs by running controlled failure experiments. Chaos Engineering lets teams observe system responses to different disruptions rather than waiting for real outages to expose weaknesses.

Teams should begin with small experiments, learn the service and its protections, and widen the scope as they gain experience. Evidence from each run can guide resilience improvements more reliably than design assumptions alone.

## Publication

Hoàng Nguyễn, a member of our team, published the article on AWS Study Group.

[View the published Facebook post](https://web.facebook.com/groups/awsstudygroupfcj/permalink/2382576232507335/?rdid=AJsGSGAEqwwkr5JE)

<!-- Add the article image or architecture diagram here. -->

## Reference

- [AWS Fault Injection Service - What is AWS FIS?](https://docs.aws.amazon.com/fis/latest/userguide/what-is.html#AWS)
