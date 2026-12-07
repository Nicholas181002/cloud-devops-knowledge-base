# Bash Loops

## Purpose

Repeat commands automatically.

## For Loop

for number in 1 2 3 4 5; do
    echo "$number"
done

## Range Example

for number in {1..5}; do
    echo "$number"
done

## While Loop

count=1

while [ "$count" -le 5 ]; do
    echo "$count"
    count=$((count + 1))
done

## Until Loop

count=1

until [ "$count" -gt 5 ]; do
    echo "$count"
    count=$((count + 1))
done

## Loop Control

break : Exit the loop
continue : Skip current iteration
sleep : Pause execution

## Practical Example

for service in nginx ssh cron; do
    systemctl is-active "$service"
done

## Important Notes

For loops iterate over values.

While loops continue while a condition is true.

Until loops continue while a condition is false.
