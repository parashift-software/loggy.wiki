# Environments Command

## Description:

Interaction with Loggy environments

## Synopsis:

`loggy environments <subcommand> [parameters]`

## Available Commands:

* ### add

   #### Description:

   Add a loggy environment.
   
   #### Synopsis:

   `loggy  environments add <name> <destination-arn> <iam-role-arn>`

   #### Parameters

   name (sring)

   > The name of the loggy environment

   destination-arn (string)

   > The Amazon Resource Name(ARN) for the AWS Kinesis log stream

   iam-role-arn

   > The Amazon Resource Name(ARN) for the IAM role the environment will use

* ### list

   #### Description:

   List all loggy environments.
   
   #### Synopsis:

   `loggy  environments list`

* ### delete

   #### Description:

   Deletes a loggy environment.
   
   #### Synopsis:

   `loggy  environments delete <name>`

   #### Parameters

   name (sring)

   > The name of the loggy environment

***

# Audit Command

## Description:

Assign environments log streams and roles

## Synopsis:

`loggy audit`