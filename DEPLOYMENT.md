# Deploy RepairProof on Render

This setup creates a free Render web service for the API and a static site for the frontend. MongoDB Atlas hosts the database. The free API service can sleep when idle and **does not preserve uploaded photos** across restarts or deployments. Use this setup for a demo; see photo storage below before using real photos.

## 1. Prepare MongoDB Atlas

1. Create an Atlas cluster and a database user with a strong password. Copy the application connection string; include a database name such as `repairproof`, and URL-encode special characters in the username and password.
2. Push this repository, including `render.yaml`, to GitHub. Do not commit `.env` files or credentials.

## 2. Create the Render services

1. In Render, choose **New > Blueprint**, connect the repository, and select `render.yaml`. Review the service names, region, and plans before creating the resources. The API is configured for the free plan in Frankfurt; check current pricing and availability.
2. When prompted, enter the Atlas connection string for `MONGODB_URI`. Render generates `JWT_SECRET` automatically; keep it private and stable, since changing it invalidates existing sign-in tokens.
3. In the new API service, open **Connect > Outbound** and add all listed IP ranges to the Atlas project's Network Access list. These addresses are shared with other Render services in the region. Once Atlas access is configured, redeploy the API if its initial deployment failed.
4. Optional: set `CLIENT_URL` on the API to the frontend's full origin, for example `https://your-site.onrender.com`, if you want to allow direct cross-origin browser requests from that frontend. The normal frontend uses the same-origin rewrite below and does not require this variable.

## 3. Connect the frontend to the API

In the static site's **Redirects/Rewrites** settings, add these two rules in this order, both with action **Rewrite**. Replace the example hostname with the actual URL of your API service:

| Source | Destination |
| --- | --- |
| `/api/*` | `https://YOUR-API.onrender.com/api/*` |
| `/*` | `/index.html` |

The first rule forwards API calls. The second serves the React app when a customer opens or refreshes a proposal link. Keep the API rule first. These rules are configured in the dashboard because the API URL is assigned when Render creates the service.

## 4. Check the deployment

Visit `https://YOUR-API.onrender.com/api/health` and confirm the response includes `"db":true`. Open the static site's URL, register a mechanic account, create a case, and open its customer link in a private window. Test approving an item and refreshing the customer link. If requests fail, check the rewrite order, API logs, Atlas connection string, and IP access list.

## Persist photos

The default free service stores uploads on an ephemeral filesystem: photo files can disappear while their database references remain. For persistent photos on Render:

1. Upgrade the API to a paid web service and attach a persistent disk mounted at `/opt/repairproof-data`.
2. Set `PHOTO_STORAGE_DIR` to `/opt/repairproof-data/uploads` on the API service and redeploy. Verify by uploading a photo, restarting the service, and opening it again.
3. Arrange backups for both the Atlas database and the uploaded files. Existing photos in the previous ephemeral directory are not automatically copied to the disk.

Alternatively, change the app to use cloud object storage before relying on photo uploads. A persistent disk has additional costs and deployment/scaling limitations; see https://render.com/docs/disks.

## Before real customer use

Set up backups and review access control, account registration, operational monitoring, and applicable privacy requirements. Customer proposal links grant access to anyone who has the link, so treat them as private. This project has not been validated here as production-ready.
