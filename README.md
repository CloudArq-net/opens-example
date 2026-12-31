# Does this pull request open a door?

A small Terraform repository that shows `cloudarq opens` as a pull request's check. It reads the plan of
the pull request and says who newly gets into an AWS role once it is applied.

Two pull requests stand open here on purpose:

- One lets every branch of a repository into the role `deploy`, where only its `prod` environment got in.
  The check fails and shows a caller that would get in.
- One keeps the role `preview` for the `main` branch alone. The check passes.

## How it works

[`.github/workflows/opens.yml`](.github/workflows/opens.yml) makes a plan, writes it as JSON and gives it to
`cloudarq opens`, built from one fixed commit of [CloudArq-net/cloudarq](https://github.com/CloudArq-net/cloudarq).
It exits 3 where a door opens, 4 where it cannot tell, and 0 where no door opens, so the pull request fails
on the first two.

The check runs when a pull request opens and at each new commit on it.

It uses no secret and signs in to no AWS account. Every role, account number and repository name in
[`main.tf`](main.tf) is made up, and [`terraform.tfstate`](terraform.tfstate) is written by hand to say what
"now" is. In a repository of your own the state stays where it is; the last two lines of the check are all
you add after your own `terraform plan -out=plan.tfplan`.

It reads who gets in, not what a role may do once somebody is in.
