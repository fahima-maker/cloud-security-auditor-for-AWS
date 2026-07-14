import boto3
from botocore.exceptions import NoCredentialsError, ClientError

print("=" * 60)
print("        CLOUD SECURITY AUDITOR FOR AWS")
print("=" * 60)

def check_s3_buckets():
    print("\n[1] Checking S3 Buckets...")
    try:
        s3 = boto3.client("s3")
        response = s3.list_buckets()

        buckets = response.get("Buckets", [])

        if not buckets:
            print("No S3 buckets found.")
        else:
            print(f"Total Buckets: {len(buckets)}")
            for bucket in buckets:
                print(f"Bucket Name : {bucket['Name']}")

    except Exception as e:
        print("Error:", e)


def check_iam_users():
    print("\n[2] Checking IAM Users...")
    try:
        iam = boto3.client("iam")
        users = iam.list_users()["Users"]

        if not users:
            print("No IAM users found.")
        else:
            print(f"Total Users: {len(users)}")
            for user in users:
                print(f"User : {user['UserName']}")

    except Exception as e:
        print("Error:", e)


def check_account_password_policy():
    print("\n[3] Checking Password Policy...")
    try:
        iam = boto3.client("iam")
        policy = iam.get_account_password_policy()["PasswordPolicy"]

        print("Minimum Password Length :", policy["MinimumPasswordLength"])
        print("Require Uppercase       :", policy["RequireUppercaseCharacters"])
        print("Require Lowercase       :", policy["RequireLowercaseCharacters"])
        print("Require Numbers         :", policy["RequireNumbers"])
        print("Require Symbols         :", policy["RequireSymbols"])

    except ClientError:
        print("No password policy configured.")
    except Exception as e:
        print("Error:", e)


def main():
    try:
        check_s3_buckets()
        check_iam_users()
        check_account_password_policy()

        print("\n" + "=" * 60)
        print("AWS SECURITY AUDIT COMPLETED")
        print("=" * 60)

    except NoCredentialsError:
        print("AWS credentials not configured.")
        print("Configure AWS CLI before running this program.")

if __name__ == "__main__":
    main()
