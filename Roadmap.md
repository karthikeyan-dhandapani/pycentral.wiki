Welcome to the pycentral wiki!

# Roadmap:

## Short-term:
1. Fix 'exit' anywhere in the SDK to prevent pycentral from quitting the process.
2. Implement Retry logic post timeout error from Central.
3. Fix bugs in refresh token class where conn.command should not be used as it contains active session. Use requests instead.
4. Fix device associate and unassociate modules for multiple device updates
5. Write unit tests and function tests
6. Fix any issues with documentation

## Long-term:
1. Auto-generate modules based on OAS file
2. Build workflows to enable user experience (MSP, onboarding, configuration).
